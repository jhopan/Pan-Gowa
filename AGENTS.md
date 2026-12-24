# Pan-Gowa

Gateway WhatsApp (GOWA) — fork lokal dari
`aldinokemal/go-whatsapp-web-multidevice` (MIT, kredit di README
*Credits*). Binary Go statis, **tanpa Docker** di lingkungan kita.

Dipakai sebagai transport WA untuk dua sistem di `../`:
- `Pan-RenunganGowa` (bot Go, broadcast renungan → REST `/send/message` + `/send/audio`)
- `Pan-AgenpulsaGowa` (bot Python, transaksi pulsa → webhook `message` masuk + REST keluar)

## Skema release (PENTING)

Semua rilis hidup di **repo `jhopan/Pan-Gowa`** (public), trigger
`Release (static purego)` di `.github/workflows/release.yml`:

| Rilis | Perilaku |
|---|---|
| `vX.Y.Z` (tag semver) | Versi permanen, idempoten (re-trigger = `--clobber`) |
| `latest` (rolling) | Asset **di-overwrite** tiap tag baru → URL stabil: `https://github.com/jhopan/Pan-Gowa/releases/download/latest/gowa-<plat>.zip` |

Alur update: edit code → `git tag vX.Y.Z && git push origin vX.Y.Z`
→ workflow bikin/update release versi + overwrite `latest` →
`gh release view latest` untuk cek.

**JANGAN** hapus atau rename tag rilis lama (aset pin di sana).
Workflow hanya boleh memakai action yang ter-pin di
`.github/workflows/actions.lock` (enforcement GitHub); `gh actions-lock`
untuk update (gh versi lama tidak punya subcommand itu).

## Build & run lokal (Windows, tanpa Docker)

```bash
cd src
CGO_ENABLED=0 go build -tags purego -o ../gowa.exe .
../gowa.exe rest -b admin:changeme
```

- Tag `purego` **wajib**: SQLite pure-Go (`modernc.org/sqlite`). Tanpa tag,
  build cgo butuh MSVC DLL yang tak ada di Windows; build cgo-off tanpa tag
  crash di SQLite.
- Versi binary: `config.AppVersion` (default `v10.9.0`), di-inject workflow
  via `-ldflags -X`.
- Auth: Basic `admin:changeme` (flag `-b`) — ganti sebelum produksi.
- Device: `POST /devices` (buat slot), `GET /devices/{id}/login` (QR),
  `GET /devices/{id}/status`. Webhook per-device:
  `PATCH /devices/{id}/webhook` (`webhook_url`, `webhook_secret`,
  `webhook_events`; HMAC `X-Hub-Signature-256: sha256=<hex>`, body
  `ts.body` bila ada `X-Hub-Delivery-Timestamp`).

## State runtime

- `storages/` + `statics/` di root repo (SQLite + upload + QR cache) —
  untracked, jangan commit. `temp_gowa.log` = log service lokal.
- Service lokal (o2ctl): `gowa-rest` (`rest -b admin:changeme`),
  `pulsa-bot` (`python -m wa_bot` dari `../Pan-AgenpulsaGowa`).
- Pairing nomor = 1x scan QR dashboard `http://localhost:3000`;
  session persist di `storages/`.

## Konvensi

- Go (module root = `src/`, import path `.../go-whatsapp-web-multidevice/...`).
  Jangan tambah dependensi yang memaksa cgo (rusak build `purego`).
- Deploy: **static binary dari release** (bukan Docker, bukan `go run`).
- Kredensial & secret (basic-auth, webhook secret) tak boleh masuk git.
