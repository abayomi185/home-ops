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
- Slice: `POST /library/files/<id>/slice` → `202` + `job_id`, poll `GET /slice-jobs/<job_id>`. Presets come from `GET /slicer/presets` (`standard` tier = sidecar bundle). Working body:

  ```json
  {
    "printer_preset": {"source": "standard", "id": "Bambu Lab X2D 0.4 nozzle"},
    "process_preset": {"source": "standard", "id": "0.20mm Standard @BBL X2D"},
    "filament_presets": [{"source": "standard", "id": "Generic PETG @BBL X2D 0.4 nozzle"}],
    "filament_colours": ["#FFFFFF"],
    "bed_type": "Textured PEI Plate",
    "process_overrides": {"filament_map_mode": "Manual", "filament_map": ["1"], "enable_prime_tower": "0"}
  }
  ```
- Print: `POST /queue/` with `printer_id`, `library_file_id`, `ams_mapping` (global tray id = `ams_id * 4 + slot`, 0-based)
- Plate clear: `POST /printers/1/clear-plate`

Gotchas:

- Confirm the spool/material with a human before slicing
- Don't slice with a local Bambu Studio CLI: results were poor. Use the sidecar, or ask for a `.gcode.3mf` exported from Bambu Studio
- AMS feeds the left nozzle (slicer extruder 1). The right nozzle can't reach `x < 20.5`
- Set `bed_type`: the default (Cool Plate) rejects PETG
- STLs are always auto-arranged (Bambuddy can't send "arrange off"), so parts within ~10 mm of the bed edge fail with "no object fully inside". Ask for a Bambu Studio export for full-bed parts
- Flat parts with raised features (e.g. stencil bridges) go feature-side down; flip the STL before uploading
- Only clear the plate after a human confirms it is physically empty
- Queue with `vibration_cali: false` unless the printer was moved or its hardware changed
