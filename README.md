# Life in the Countryside Planner · ARA 5995

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5995/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5995/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Life in the Countryside Planner logo">

**Planner for the week on the rural property.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Planner for the week on the rural property. The demo is offline and deterministic: same input, same output, every time.

- A deadline becomes a weekly number: field tasks left divided by plan weeks. Adjust the pace to the season, never skip the task the crop depends on.
- The countryside week has its own rhythm: plan the trips to town, the market list and the diary by season, not by hurry.
- Progress is information, not pressure: a slower field week is data for the plan, and the season sets the pace before any deadline. For animal, pest, health or emergency decisions, seek a qualified professional or emergency services.
- Everything stays on this device: export a local JSON backup you control; nothing about your property, animals, customers or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:59950> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Planned countryside week tasks** = `58.0`
- **Already done** = `14.5`
- **Done per week** = `1.0`
- **Weeks in the plan** = `10.0`

Outputs:

- **Still to do**: `43.5`
- **Needed per week**: `4.35`
- **Projected by the deadline**: `24.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5995 demo
Life in the Countryside Planner
{"agent": "ara5995", "name": "Life in the Countryside Planner", "inputs": [58.0, 14.5, 1.0, 10.0], "result": [43.5, 4.35, 24.5, 25.0]}
$ ./bin/ara5995 calculate 58.0 14.5 1.0 10.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5995","port":59950}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your property, crops, animals and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. It does not replace a qualified agronomist, veterinarian or emergency services, gives no personalized agronomic or veterinary recommendation and promises no yield or price. Animal handling, pests, health and emergencies are educational only. The countryside week has its own rhythm: plan the trips to town, the market list and the diary by season, not by hurry.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (59xx · Field, Agriculture & Rural Life).
