use axum::{
    extract::{Path, State},
    http::{header::CONTENT_TYPE, HeaderValue, Method, StatusCode},
    response::Html,
    routing::{get, post},
    Json, Router,
};
use base64::{engine::general_purpose::STANDARD as BASE64, Engine as _};
use serde::{Deserialize, Serialize};
use serde_json::{json, Value};
use std::{collections::HashSet, env, sync::Arc, time::Duration};
use tower_http::cors::{Any, CorsLayer};

const SPL_TOKEN_PROGRAM: &str = "TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA";
const TOKEN_2022_PROGRAM: &str = "TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb";
const COMPUTE_BUDGET_PROGRAM: &str = "ComputeBudget111111111111111111111111111111";
const MAX_ACCOUNTS_PER_TX: usize = 15;
const CLOSE_ACCOUNT_OPCODE: u8 = 9;
const SET_CU_LIMIT_OPCODE: u8 = 2;
const SET_CU_PRICE_OPCODE: u8 = 3;
const BASE_TX_FEE_LAMPORTS: u64 = 5_000;

struct AppState { client: reqwest::Client, rpc_url: String }

#[derive(Serialize, Clone)]
struct EmptyAccount {
    pubkey: String, mint: String, program_id: String,
    program_label: String, lamports: u64, sol: f64,
}

#[derive(Serialize)]
struct ScanResponse {
    wallet: String, mode: &'static str, empty_count: usize,
    total_lamports: u64, total_sol: f64, accounts: Vec<EmptyAccount>,
}

#[derive(Deserialize)]
struct PrepareRequest {
    wallet: String,
    accounts: Option<Vec<String>>,
    priority_tier: Option<String>,
}

#[derive(Serialize)]
struct PrepareResponse {
    wallet: String, blockhash: String, transaction_base64: String,
    included_count: usize, remaining_count: usize,
    total_lamports: u64, total_sol: f64,
    priority_tier: String,
    compute_unit_limit: u32,
    compute_unit_price_micro_lamports: u64,
    estimated_fee_lamports: u64,
    accounts: Vec<EmptyAccount>,
}

#[derive(Deserialize)]
struct BroadcastRequest { signed_transaction_base64: String }

#[derive(Serialize)]
struct BroadcastResponse { signature: String }

#[derive(Serialize)]
struct ErrorResponse { error: String }

type ApiError = (StatusCode, Json<ErrorResponse>);

fn api_err(status: StatusCode, msg: impl Into<String>) -> ApiError {
    (status, Json(ErrorResponse { error: msg.into() }))
}

fn resolve_priority_tier(tier: Option<&str>) -> (&'static str, u64) {
    match tier.unwrap_or("normal").to_ascii_lowercase().as_str() {
        "fast" => ("fast", 500_000),
        "turbo" => ("turbo", 2_000_000),
        _ => ("normal", 0),
    }
}

#[tokio::main]
async fn main() {
    let rpc_url = env::var("RPC_URL").unwrap_or_else(|_| "https://api.mainnet.solana.com".to_string());
    let port = env::var("PORT").unwrap_or_else(|_| "3000".to_string());
    let client = reqwest::Client::builder()
        .timeout(Duration::from_secs(15)).build().expect("HTTP client error");
    let state = Arc::new(AppState { client, rpc_url });

    let cors = match env::var("ALLOWED_ORIGIN") {
        Ok(origin) if !origin.is_empty() => CorsLayer::new()
            .allow_origin(origin.parse::<HeaderValue>().expect("Invalid ALLOWED_ORIGIN"))
            .allow_methods([Method::GET, Method::POST])
            .allow_headers([CONTENT_TYPE]),
        _ => CorsLayer::new()
            .allow_origin(Any)
            .allow_methods([Method::GET, Method::POST])
            .allow_headers([CONTENT_TYPE]),
    };

    let app = Router::new()
        .route("/", get(serve_ui))
        .route("/api/health", get(health_check))
        .route("/api/scan/{wallet}", get(scan_wallet))
        .route("/api/prepare", post(prepare_reclaim))
        .route("/api/broadcast", post(broadcast_tx))
        .with_state(state)
        .layer(cors);

    let listener = tokio::net::TcpListener::bind(format!("0.0.0.0:{port}"))
        .await.expect("Could not bind port");
    println!("ZEROED running at http://127.0.0.1:{port}");
    println!("Press CTRL + c anytime to stop the server.");
    axum::serve(listener, app).await.unwrap();
}

async fn serve_ui() -> Html<&'static str> { Html(include_str!("../public/index.html")) }
async fn health_check() -> Json<Value> {
    Json(json!({ "status": "ok", "service": "zeroed", "max_batch": MAX_ACCOUNTS_PER_TX }))
}

async fn scan_wallet(
    State(state): State<Arc<AppState>>,
    Path(wallet): Path<String>,
) -> Result<Json<ScanResponse>, ApiError> {
    if decode_pubkey(&wallet).is_err() {
        return Err(api_err(StatusCode::BAD_REQUEST, "Invalid Solana wallet address."));
    }
    let accounts = scan_all_safe_accounts(&state, &wallet).await?;
    let total_lamports: u64 = accounts.iter().map(|a| a.lamports).sum();
    Ok(Json(ScanResponse {
        wallet, mode: "zero-balance-only", empty_count: accounts.len(),
        total_lamports, total_sol: total_lamports as f64 / 1_000_000_000.0, accounts,
    }))
}

async fn prepare_reclaim(
    State(state): State<Arc<AppState>>,
    Json(req): Json<PrepareRequest>,
) -> Result<Json<PrepareResponse>, ApiError> {
    let wallet = req.wallet.trim().to_string();
    if decode_pubkey(&wallet).is_err() {
        return Err(api_err(StatusCode::BAD_REQUEST, "Invalid Solana wallet address."));
    }
    let verified = scan_all_safe_accounts(&state, &wallet).await?;
    let filtered: Vec<EmptyAccount> = match req.accounts {
        Some(ref wanted) if !wanted.is_empty() => {
            let allow: HashSet<&str> = wanted.iter().map(|s| s.as_str()).collect();
            verified.into_iter().filter(|a| allow.contains(a.pubkey.as_str())).collect()
        }
        _ => verified,
    };
    if filtered.is_empty() {
        return Err(api_err(StatusCode::BAD_REQUEST, "No safely closable zero-balance accounts found."));
    }
    let total_eligible = filtered.len();
    let batch: Vec<EmptyAccount> = filtered.into_iter().take(MAX_ACCOUNTS_PER_TX).collect();
    let remaining_count = total_eligible.saturating_sub(batch.len());

    let (tier_label, cu_price) = resolve_priority_tier(req.priority_tier.as_deref());
    let cu_limit: u32 = if cu_price > 0 { 10_000 + (batch.len() as u32) * 6_000 } else { 0 };
    let priority_lamports = ((cu_limit as u128 * cu_price as u128) / 1_000_000) as u64;
    let estimated_fee_lamports = BASE_TX_FEE_LAMPORTS + priority_lamports;

    let bh_res = rpc_call(&state.client, &state.rpc_url, "getLatestBlockhash", json!([{ "commitment": "confirmed" }]))
        .await.map_err(|m| api_err(StatusCode::BAD_GATEWAY, m))?;
    let blockhash = bh_res["value"]["blockhash"].as_str()
        .ok_or_else(|| api_err(StatusCode::BAD_GATEWAY, "Solana did not return a blockhash."))?
        .to_string();

    let tx_bytes = build_close_accounts_tx(&wallet, &batch, &blockhash, cu_limit, cu_price)
        .map_err(|m| api_err(StatusCode::INTERNAL_SERVER_ERROR, m))?;
    let total_lamports: u64 = batch.iter().map(|a| a.lamports).sum();

    Ok(Json(PrepareResponse {
        wallet, blockhash, transaction_base64: BASE64.encode(&tx_bytes),
        included_count: batch.len(), remaining_count, total_lamports,
        total_sol: total_lamports as f64 / 1_000_000_000.0,
        priority_tier: tier_label.to_string(),
        compute_unit_limit: cu_limit,
        compute_unit_price_micro_lamports: cu_price,
        estimated_fee_lamports,
        accounts: batch,
    }))
}

async fn broadcast_tx(
    State(state): State<Arc<AppState>>,
    Json(req): Json<BroadcastRequest>,
) -> Result<Json<BroadcastResponse>, ApiError> {
    let tx_b64 = req.signed_transaction_base64.trim();
    let raw = BASE64.decode(tx_b64)
        .map_err(|_| api_err(StatusCode::BAD_REQUEST, "Invalid base64 transaction."))?;
    if raw.len() < 100 || raw.len() > 1232 {
        return Err(api_err(StatusCode::BAD_REQUEST, "Transaction size outside Solana limits."));
    }
    let params = json!([tx_b64, { "encoding": "base64", "preflightCommitment": "confirmed", "maxRetries": 3 }]);
    let res = rpc_call(&state.client, &state.rpc_url, "sendTransaction", params)
        .await.map_err(|m| api_err(StatusCode::BAD_GATEWAY, m))?;
    let signature = res.as_str()
        .ok_or_else(|| api_err(StatusCode::BAD_GATEWAY, "Missing signature from Solana."))?
        .to_string();
    Ok(Json(BroadcastResponse { signature }))
}

async fn rpc_call(client: &reqwest::Client, rpc_url: &str, method: &str, params: Value) -> Result<Value, String> {
    let body = json!({ "jsonrpc": "2.0", "id": 1, "method": method, "params": params });
    let response = client.post(rpc_url).json(&body).send().await
        .map_err(|e| format!("Network error: {e}"))?;
    if !response.status().is_success() {
        return Err(format!("Solana server replied with status {}", response.status()));
    }
    let resp: Value = response.json().await.map_err(|e| format!("Bad RPC reply: {e}"))?;
    if let Some(err) = resp.get("error") {
        return Err(format!("Solana RPC error: {err}"));
    }
    Ok(resp["result"].clone())
}

async fn scan_all_safe_accounts(state: &AppState, wallet: &str) -> Result<Vec<EmptyAccount>, ApiError> {
    let mut accounts = Vec::new();
    let mut seen = HashSet::new();
    for (label, program_id) in [("SPL Token", SPL_TOKEN_PROGRAM), ("Token-2022", TOKEN_2022_PROGRAM)] {
        let params = json!([wallet, { "programId": program_id }, { "encoding": "jsonParsed", "commitment": "confirmed" }]);
        let res = rpc_call(&state.client, &state.rpc_url, "getTokenAccountsByOwner", params)
            .await.map_err(|m| api_err(StatusCode::BAD_GATEWAY, m))?;
        for item in res["value"].as_array().cloned().unwrap_or_default() {
            if let Some(acc) = check_safely_closable(&item, wallet, program_id, label) {
                if acc.pubkey != wallet && seen.insert(acc.pubkey.clone()) {
                    accounts.push(acc);
                }
            }
        }
    }
    Ok(accounts)
}

fn check_safely_closable(item: &Value, wallet: &str, program_id: &str, program_label: &str) -> Option<EmptyAccount> {
    let pubkey = item["pubkey"].as_str()?.to_string();
    let lamports = item["account"]["lamports"].as_u64()?;
    let info = &item["account"]["data"]["parsed"]["info"];
    if info["tokenAmount"]["amount"].as_str()? != "0" { return None; }
    if info["state"].as_str().unwrap_or("") != "initialized" { return None; }
    if info["isNative"].as_bool().unwrap_or(false) { return None; }
    if let Some(ca) = info["closeAuthority"].as_str() { if ca != wallet { return None; } }
    if let Some(exts) = info["extensions"].as_array() {
        for ext in exts {
            if ext["extension"].as_str() == Some("transferFeeAmount") {
                let zero = match &ext["state"]["withheldAmount"] {
                    Value::Number(n) => n.as_u64() == Some(0),
                    Value::String(s) => s == "0",
                    Value::Null => true,
                    _ => false,
                };
                if !zero { return None; }
            }
        }
    }
    Some(EmptyAccount {
        pubkey, mint: info["mint"].as_str().unwrap_or("unknown").to_string(),
        program_id: program_id.to_string(), program_label: program_label.to_string(),
        lamports, sol: lamports as f64 / 1_000_000_000.0,
    })
}

fn decode_pubkey(addr: &str) -> Result<[u8; 32], String> {
    if addr.len() < 32 || addr.len() > 44 { return Err(format!("Invalid key length: {addr}")); }
    let bytes = bs58::decode(addr).into_vec().map_err(|_| format!("Invalid base58 key: {addr}"))?;
    bytes.try_into().map_err(|_| format!("Key must be 32 bytes: {addr}"))
}

fn encode_compact_u16(out: &mut Vec<u8>, mut val: usize) {
    loop {
        let elem = (val & 0x7f) as u8;
        val >>= 7;
        if val == 0 { out.push(elem); break; }
        out.push(elem | 0x80);
    }
}

fn build_close_accounts_tx(
    wallet: &str,
    accounts: &[EmptyAccount],
    blockhash: &str,
    cu_limit: u32,
    cu_price_micro_lamports: u64,
) -> Result<Vec<u8>, String> {
    let mut keys = vec![decode_pubkey(wallet)?];
    let (mut uses_spl, mut uses_t22) = (false, false);
    let mut targets = Vec::with_capacity(accounts.len());
    for acc in accounts {
        if keys.len() > 250 { return Err("Too many accounts in one transaction.".to_string()); }
        let idx = keys.len() as u8;
        keys.push(decode_pubkey(&acc.pubkey)?);
        let is_t22 = acc.program_id == TOKEN_2022_PROGRAM;
        if is_t22 { uses_t22 = true; } else { uses_spl = true; }
        targets.push((idx, is_t22));
    }

    let (mut ro_unsigned, mut spl_idx, mut t22_idx, mut cb_idx) = (0u8, None, None, None);
    if uses_spl { spl_idx = Some(keys.len() as u8); keys.push(decode_pubkey(SPL_TOKEN_PROGRAM)?); ro_unsigned += 1; }
    if uses_t22 { t22_idx = Some(keys.len() as u8); keys.push(decode_pubkey(TOKEN_2022_PROGRAM)?); ro_unsigned += 1; }
    if cu_price_micro_lamports > 0 {
        cb_idx = Some(keys.len() as u8);
        keys.push(decode_pubkey(COMPUTE_BUDGET_PROGRAM)?);
        ro_unsigned += 1;
    }

    let mut tx = Vec::with_capacity(512);
    encode_compact_u16(&mut tx, 1);
    tx.extend_from_slice(&[0u8; 64]);
    tx.extend_from_slice(&[1, 0, ro_unsigned]);
    encode_compact_u16(&mut tx, keys.len());
    for k in &keys { tx.extend_from_slice(k); }
    tx.extend_from_slice(&decode_pubkey(blockhash)?);

    let ix_count = targets.len() + if cb_idx.is_some() { 2 } else { 0 };
    encode_compact_u16(&mut tx, ix_count);

    if let Some(cb) = cb_idx {
        // SetComputeUnitLimit(u32) -> [2, u32 LE]
        tx.push(cb);
        encode_compact_u16(&mut tx, 0);
        encode_compact_u16(&mut tx, 5);
        tx.push(SET_CU_LIMIT_OPCODE);
        tx.extend_from_slice(&cu_limit.to_le_bytes());

        // SetComputeUnitPrice(u64) -> [3, u64 LE]
        tx.push(cb);
        encode_compact_u16(&mut tx, 0);
        encode_compact_u16(&mut tx, 9);
        tx.push(SET_CU_PRICE_OPCODE);
        tx.extend_from_slice(&cu_price_micro_lamports.to_le_bytes());
    }

    for (acc_idx, is_t22) in targets {
        let p_idx = if is_t22 { t22_idx.ok_or("Missing T22 index")? } else { spl_idx.ok_or("Missing SPL index")? };
        tx.push(p_idx);
        encode_compact_u16(&mut tx, 3);
        tx.extend_from_slice(&[acc_idx, 0, 0]);
        encode_compact_u16(&mut tx, 1);
        tx.push(CLOSE_ACCOUNT_OPCODE);
    }
    if tx.len() > 1232 { return Err("Transaction exceeded 1232-byte limit.".to_string()); }
    Ok(tx)
}
