# Running an LNCR Electrum server on a modern OS

This fork is ElectrumX **1.9.2** (2018). It pins `aiohttp==3.7.4`,
`plyvel==1.2.0`, `aiorpcX>=0.10.1,<0.11` and Python 3.6/3.7, so it cannot be
installed on Ubuntu 22.04 (Python 3.10) or 24.04 (Python 3.12) — which is why
[`electrumx-installer`](https://github.com/MerlinMagic2018/electrumx-installer)
was limited to Ubuntu 18.04.

The LNCR **node** is unaffected: `LNCR-v2.0.3-pc-linux-gnu` statically links its
dependencies and runs unmodified on Ubuntu 24.04.

## What this directory contains

`lncr-support.patch` adds LNCR to current upstream ElectrumX (2.0.x). It is a
`git diff` against [spesmilo/electrumx](https://github.com/spesmilo/electrumx)
at commit `b267f3c` and touches five files:

| File | Purpose |
|------|---------|
| `src/electrumx/lib/coins.py` | `LightningCashReborn` (mainnet), `LightningCashRebornTestnet`, `LNCRDaemon` |
| `tests/test_lncr_coin.py` | 18 tests over live-chain vectors |
| `tests/lncr_vectors.json` | real blocks + daemon-confirmed address vectors |
| `tests/lncr_testnet_capture.txt` | raw testnet daemon transcript backing the fixtures |
| `tests/blocks/lncr_mainnet_888.json` | block fixture required by upstream's coin-coverage test |

The coin class is **not** part of upstream ElectrumX: this patch is what
provides LNCR support.

### Coin parameters (from `src/chainparams.cpp` of LightningCash-R v2.0.3)

- P2PKH version byte `0x1c` (28) → addresses start with `C`
- P2SH version bytes `0x32` (50) and `0x05` (5)
- WIF `0xb0` (176)
- bech32 HRP `lncr`
- genesis `35f373b6fed4342ef20327917f756dc5fe76b4f2c111ac0a1c52ba408764709b`
- 80-byte headers, double-SHA256 block hashing, SegWit active from height 0
- RPC port 9112, P2P port 9113, 10-second block target, yespower PoW
  (ElectrumX never validates PoW, so only the header layout matters)

### `LNCRDaemon` shim

LightningCash-Reborn is a Bitcoin Core **0.16**-era codebase. Its
`getmempoolinfo` has no `incrementalrelayfee` field (added in Core 0.17), so
upstream's `Daemon.mempool_info()` raises `KeyError` for protocol-1.7 clients.
`LNCRDaemon` falls back to `minrelaytxfee`.

## Install (mainnet)

The node must run with `txindex=1`, `rpcserialversion=0`, `rpcworkqueue=1024`.

```bash
git clone https://github.com/spesmilo/electrumx /opt/electrumx-lncr
cd /opt/electrumx-lncr
git checkout b267f3c
git apply /path/to/lncr-support.patch

python3 -m venv venv
./venv/bin/pip install -e ".[leveldb]"

mkdir -p /db/lncr /etc/electrumx-lncr
openssl req -x509 -newkey rsa:2048 -nodes -days 3650 \
  -keyout /etc/electrumx-lncr/server.key -out /etc/electrumx-lncr/server.crt \
  -subj "/CN=lncr-electrumx"

DB_DIRECTORY=/db/lncr \
DAEMON_URL=http://rpcuser:rpcpassword@127.0.0.1:9112/ \
COIN=LNCR NET=mainnet DB_ENGINE=leveldb \
SERVICES='tcp://0.0.0.0:50001,ssl://0.0.0.0:50002,rpc://127.0.0.1:8000' \
SSL_CERTFILE=/etc/electrumx-lncr/server.crt \
SSL_KEYFILE=/etc/electrumx-lncr/server.key \
PEER_DISCOVERY=OFF \
./venv/bin/electrumx_server
```

Notes:

- The TLS key must be readable by whichever user runs the server. If it runs as
  an unprivileged user, use `root:<group> 0640` on `server.key`; a
  `root:root 0600` key lets the sync finish and then fails the SSL listener
  with `PermissionError`.
- `PEER_ANNOUNCE` is parsed as "non-empty means true", so leave it empty to
  disable announcing; writing `false` enables it.
- ElectrumX indexes the chain from genesis before it opens the client ports.
  On the live LNCR chain (9.39M blocks, 9.68M txs) the initial sync took
  2h 19m on a 6-core VPS at roughly 1,100 tx/s. Your hardware will differ.

## Install (testnet)

LNCR testnet uses the same genesis block as mainnet (`chainparams.cpp` passes
the same `CreateGenesisBlock(...)` arguments and `amount.h` sets
`COIN_SCALE = 1`), but different address versions and ports:

```bash
# testnet reuses the certificate generated in the mainnet step above, or
# generate a separate one with the same openssl command
COIN=LNCR NET=testnet \
DAEMON_URL=http://rpcuser:rpcpassword@127.0.0.1:59112/ \
DB_DIRECTORY=/db/lncr-testnet DB_ENGINE=leveldb \
SERVICES='tcp://127.0.0.1:51001,ssl://127.0.0.1:51002,rpc://127.0.0.1:8100' \
SSL_CERTFILE=/etc/electrumx-lncr/server.crt \
SSL_KEYFILE=/etc/electrumx-lncr/server.key \
./venv/bin/electrumx_server
```

Run `lightningcashrd -testnet` for the daemon side (P2P 59113, RPC 59112).

## Verify

`verify-transcript.txt` records the real output of this procedure on a pristine
upstream checkout: `git apply --check` clean at `b267f3c`, then
`DB_ENGINE=leveldb python -m pytest tests/test_lncr_coin.py -q` →
**18 passed**.

```bash
# unit tests for the coin class
DB_ENGINE=leveldb ./venv/bin/python -m pytest tests/test_lncr_coin.py -q

# server state
./venv/bin/electrumx_rpc getinfo
```

## Known caveat: `rpcserialversion=0`

With the setting the official LNCR instructions require, the daemon's
`getblock(...,0)` returns transactions **without witness data**, so raw tx hex
served to wallets carries no witness. Txids and block hashes are unaffected
(txids exclude witness, block hashes cover only the 80-byte header), so
indexing stays correct. Running the node with `rpcserialversion=1` removes the
caveat.

## This fork

Kept for reference and for anyone still running Ubuntu 18.04. It will not be
updated for modern Python; use the patch above instead.
