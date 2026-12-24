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

A request to print is the go-ahead. Do the checks below yourself, then start without asking for confirmation. Never print something nobody asked for.

1. **Filament:** use black PETG in A4 (global tray `3`) unless the request or the project's docs name another. Check in the status that the tray holds it (`PETG`, `161616FF`).
2. **Printer:** connected, `state` is `IDLE` or `FINISH`, door closed, no `hms_errors`, nothing else active in the queue.
3. **Plate:** turn the chamber light on, take a fresh snapshot and look at it. If the textured PEI plate is in place and clearly empty, clear the hold.
4. **Slice:** no warnings, fits the plate, right filament, and only the pauses you expect.
5. Queue it, check that it starts, then say what is printing, in which filament and for how long. If it will pause for someone to insert parts, say when.

Ask only if a check fails or you can't tell, for example when something is on the plate or the picture is too dark to judge. Say what you saw, and ask once.

### Gotchas

- Don't slice with a local Bambu Studio CLI: results were poor. Use the sidecar, or ask for a `.gcode.3mf` exported from Bambu Studio
- AMS feeds the left nozzle (slicer extruder 1). The right nozzle can't reach `x < 20.5`
- Queue with `vibration_cali: false` unless the printer was moved or its hardware changed
- Virtual printer: bind IP `0.0.0.0` (pod IPs change; the UI dropdown only lists the current one, so set it with a logged-in session)
- Slicer: add the VP by IP `10.1.5.97` with the X2D's access code. Append the CA (Settings → Virtual Printer → Slicer certificate) to `/Applications/BambuStudio.app/Contents/Resources/cert/printer.cer`; redo after every Bambu Studio update, otherwise connecting fails with `code=-1`
