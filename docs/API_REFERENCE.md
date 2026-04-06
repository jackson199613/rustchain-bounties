 # RustChain API Reference & Miner Guide (V2 Draft)

This document provides a high-accuracy reference for the RustChain node API and the native Rust miner configuration, based on the `rustchain-miner` source code (v2.2.1-rip200).

---

## Part 1: API Reference

**Base URL:** `https://50.28.86.131`  
**Protocol:** HTTPS (Self-signed certificate)

### Endpoints

#### 1. GET `/health`
Check node health, uptime, and version.

**Response Example (200 OK):**
```json
{
  "ok": true,
  "version": "2.2.1-rip200",
  "uptime_s": 31284,
  "db_rw": true
}
```

#### 2. GET `/epoch`
Retrieve current blockchain epoch information.

**Response Example (200 OK):**
```json
{
  "epoch": 104,
  "slot": 15066,
  "blocks_per_epoch": 144,
  "enrolled_miners": 30,
  "epoch_pot": 1.5
}
```

#### 3. POST `/attest/challenge`
Request a new hardware attestation challenge.

**Request Body:** `{}` (Empty JSON)

**Response Example (201 Created):**
```json
{
  "nonce": "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6",
  "server_time": 1670000000,
  "expires_at": 1670003600
}
```

#### 4. POST `/attest/submit`
Submit a completed hardware attestation for verification.

**Request Body Example:**
```json
{
  "miner": "my_wallet_id",
  "miner_id": "my_wallet_id",
  "nonce": "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6",
  "report": {
    "cpu_model": "Apple M1",
    "cpu_cores": 8,
    "ram_gb": 16,
    "os": "macos"
  },
  "device": {
    "device_family": "apple-silicon",
    "device_arch": "aarch64",
    "device_model": "MacBookPro17,1"
  },
  "signals": {
    "macs": ["00:1a:2b:3c:4d:5e"],
    "uptime": 86400
  },
  "fingerprint": {
    "all_passed": true,
    "checks": {
      "cpu_id": {
        "passed": true,
        "data": "GenuineApple"
      },
      "pvr_check": {
        "passed": true,
        "data": "0x00010002"
      }
    }
  }
}
```

**Response Example (200 OK):**
```json
{
  "status": "success",
  "error": null,
  "reward_eligible": true
}
```

#### 5. POST `/epoch/enroll`
Enroll a miner in the current epoch.

**Request Body:**
```json
{
  "miner_pubkey": "my_wallet_id",
  "miner_id": "my_wallet_id",
  "device": {
    "family": "apple-silicon",
    "arch": "aarch64"
  }
}
```

**Response Example (200 OK):**
```json
{
  "status": "enrolled",
  "epoch": 104
}
```

#### 6. GET `/wallet/balance`
Check the RTC balance for a specific miner/wallet ID.

**Query Parameters:**
- `miner_id`: (Required) The wallet ID to check.

**Example:** `GET /wallet/balance?miner_id=my_wallet_id`

**Response Example (200 OK):**
```json
{
  "miner_id": "my_wallet_id",
  "amount_rtc": 10.5,
  "amount_i64": 10500000000
}
```

---

## Part 2: Miner Guide (Native Rust)

The `rustchain-miner` is the high-performance native implementation for RustChain. It performs full RIP-PoA hardware fingerprinting.

### Configuration (CLI Flags)

| Flag | Argument | Default | Description |
|------|----------|---------|-------------|
| `--wallet` | `<STRING>` | None | **Required.** Your wallet or miner identifier. |
| `--node` | `<URL>` | `https://50.28.86.131` | The RustChain node to communicate with. |
| `--dry-run` | None | N/A | Build and display the attestation payload without submitting it. |
| `--show-payload` | None | N/A | Print the exact JSON payload being sent to the node. |
| `--test-only` | None | N/A | Run local hardware fingerprinting checks only (useful for debugging). |

### Quick Start

1. **Build the miner:**
   ```bash
   cargo build --release
   ```

2. **Run with your wallet:**
   ```bash
   ./target/release/rustchain-miner --wallet my_wallet_id
   ```

3. **Verify locally (Dry Run):**
   ```bash
   ./target/release/rustchain-miner --wallet my_wallet_id --dry-run --show-payload
   ```

### Running as a Systemd Service (Linux)

Create `/etc/systemd/system/rustchain-miner.service`:

```ini
[Unit]
Description=RustChain Native Miner
After=network.target

[Service]
Type=simple
User=your_user
ExecStart=/usr/local/bin/rustchain-miner --wallet your_wallet_id
Restart=always
RestartSec=10
Environment=RUST_LOG=info

[Install]
WantedBy=multi-user.target
```

---
*Generated based on source code in `rustchain-miner/src/` as of April 2026.*
