# Lithuanian localization

Lithuanian uses the Latin script (`Latn`). The interface language is registered as `lt` and is
available in Settings → General → Language.

## Terminology decisions

- Noise Reduction — Triukšmo slopinimas
- Noise Reduction Strength — Triukšmo slopinimo stiprumas
- Color Noise Reduction — Spalvinio triukšmo slopinimas
- Tint — Atspalvis
- Spot Color — Baltos spalvos balanso pipetė
- Filter by — Atrankos kriterijai
- Same folder as original photos — Originalios nuotraukos aplankas
- Red Eye Removal — Raudonų akių koregavimas
- Basic — Pagrindinis
- Remove location info — Pašalinti vietovės duomenis

## Validation

Run `cargo xtask ci` from the workspace root. It includes formatting, linting, tests,
translation-gap reporting, parity checks and the WebAssembly check. The Lithuanian glyph test
checks the letters ą č ę ė į š ų ū ž and their uppercase forms, plus Lithuanian quotation marks.
