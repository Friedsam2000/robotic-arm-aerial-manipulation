# 3D printing

All printed parts of the prototype were made on a Creality Ender 3 S1 Pro (about 350 EUR) in PETG filament.
Orient the parts so that the layers lie perpendicular to the force they carry in operation.

The folder `cura_profiles/` holds three Ultimaker Cura profiles (import them in Cura under Preferences,
Profiles). They change these settings from the Creality base profile:

| Profile | Used for | Layer height | Infill | Nozzle / bed | Print speed | Supports | Bed adhesion | Other |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `PETG_Axle_Print` | axles | 0.16 mm | 50 % | 230 / 85 °C | 50 mm/s | on | raft | |
| `PETG_Gears_Print` | gears | 0.16 mm | 50 % | 230 / 85 °C | 50 mm/s | on | none | |
| `PETG_Side_Braces_Print` | side braces | 0.2 mm | 30 % | 230 / 85 °C | 60 mm/s | off | none | walls 2 mm, top/bottom 1 mm |

All three use a fan speed of 60 % and a retraction of 3 mm at 30 mm/s.

The geometry of the parts is in the STEP models in `../cad/`.

The profiles and these notes are under CC BY 4.0 ([`../LICENSE-CC-BY-4.0`](../LICENSE-CC-BY-4.0)).
