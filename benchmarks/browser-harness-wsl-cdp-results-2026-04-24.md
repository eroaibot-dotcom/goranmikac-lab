# Browser Harness Benchmark Results

## Kontekst
- Datum: 2026-04-24
- Okruženje: WSL2 -> Windows Chrome CDP preko portproxy-ja
- CDP endpoint iz WSL-a: `http://172.18.160.1:9223/json/version`
- Aktivni websocket: `ws://172.18.160.1:9223/devtools/browser/5c9a2a17-9cc4-487e-b0af-de9b96685e65`
- Attach način: `BU_CDP_WS` (fallback koji zaobilazi lokalni process-detection u `browser-harness --setup`)

## Benchmark rerun (5 iteracija)
- runs_ms: `[4138.52, 4121.32, 4155.01, 4178.70, 4127.37]`
- median_ms: `4138.52`
- mean_ms: `4144.18`
- min_ms: `4121.32`
- max_ms: `4178.70`

## GO/NO-GO
- **GO** za WSL execution putem `BU_CDP_WS` + Windows portproxy rute.
- **NO-GO** za oslanjanje na `browser-harness --setup` auto-detect u ovom setupu (javlja "no Chrome/Edge process detected" iz WSL-a, iako CDP radi).

## Operativna preporuka
1. Za WSL workflow standardizirati `BU_CDP_WS` prema host-IP:9223.
2. Zadržati Windows `netsh interface portproxy` pravilo za 9223->9222.
3. `--setup` koristiti samo kao best-effort dijagnostiku; ne kao hard gate za benchmark/pogon kada je remote WS već validiran.
