# Bambuddy

UI: `https://bambubuddy.local.${DOMAIN}`. Manages the X2D (printer id `1`, `X2D-Mark-I`).

## Agent access

API key header `X-API-Key`. Key and URL are in the [nix-secrets](https://github.com/abayomi185/nix-secrets) repo at `shared/bambuddy.enc.yaml` (`url`, `api_key`). Decrypt one value at a time with the age key from that repo's `.envrc`:

```sh
BB_KEY=$(sops decrypt --extract '["api_key"]' shared/bambuddy.enc.yaml)
```

Endpoints (`/api/v1`, full spec at `/openapi.json`):

- Status: `GET /printers/1/status` (`ams[].tray[]`, `ams_extruder_map`, `awaiting_plate_clear`)
- Upload: `POST /library/files/` (multipart `file`) → `{"id": ...}`
- Slice: `POST /library/files/<id>/slice` → `202` + `job_id`, poll `GET /slice-jobs/<job_id>`. Needs the `bambu-studio-api` sidecar enabled in Settings → Workflow → Slicer
- Print: `POST /queue/` with `printer_id`, `library_file_id`, `ams_mapping` (global tray id = `ams_id * 4 + slot`, 0-based)
- Plate clear: `POST /printers/1/clear-plate`
- Camera: `GET /printers/1/camera/snapshot` (JPEG)
- Light: `POST /printers/1/chamber-light?on=true`

### Starting a print

A request to print is the go-ahead: use your judgement and start it without asking for confirmation. Default to black PETG in A4 (global tray `3`).

First make sure the printer is idle and healthy, the filament matches and the slice has no surprises. With the chamber light on, look at a fresh snapshot, and clear the plate if it is visibly empty. Ask only if something looks wrong or you can't tell.

### Gotchas

- Don't slice with a local Bambu Studio CLI: results were poor. Use the sidecar, or ask for a `.gcode.3mf` exported from Bambu Studio
- AMS feeds the left nozzle (slicer extruder 1). The right nozzle can't reach `x < 20.5`
- Queue with `vibration_cali: false` unless the printer was moved or its hardware changed
- Virtual printer: bind IP `0.0.0.0` (pod IPs change; the UI dropdown only lists the current one, so set it with a logged-in session)
- Slicer: add the VP by IP `10.1.5.97` with the X2D's access code. Append the CA (Settings → Virtual Printer → Slicer certificate) to `/Applications/BambuStudio.app/Contents/Resources/cert/printer.cer`; redo after every Bambu Studio update, otherwise connecting fails with `code=-1`
