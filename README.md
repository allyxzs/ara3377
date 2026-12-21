# Money Math Visual Builder · ARA 3377

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Builds budgets and change visually: perimeter, area, copies and diagonal at any scale.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Builds budgets and change visually: perimeter, area, copies and diagonal at any scale. The demo is offline and deterministic: same input, same output, every time.

- Doubling the side quadruples the area — scale with respect.
- Perimeter grows in a line, area grows in a square.
- The margin covers cutting, spacing and one honest mistake.
- Draw it on graph paper once; your eye learns faster than the formula.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:33770> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Side / radius** = `20.0`
- **Copies to build** = `4.0`
- **Scale (%)** = `100.0`
- **Margin (%)** = `15.0`

Outputs:

- **Perimeter (one)**: `80.0`
- **Area (one)**: `400.0`
- **Total area with margin**: `1840.0`
- **Diagonal**: `28.28`

```console
$ ./bin/ara3377 demo
Money Math Visual Builder
{"agent": "ara3377", "name": "Money Math Visual Builder", "inputs": [20.0, 4.0, 100.0, 15.0], "result": [80.0, 400.0, 1840.0, 28.28]}
$ ./bin/ara3377 calculate 20.0 4.0 100.0 15.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3377","port":33770}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

This is a playful learning aid: formulas are exact for the model shown (arithmetic steps, quadratic pattern fit, square/circle geometry), but real-world patterns can break the model. Probability here is for dice, coins and classroom play — never betting advice. Check surprising results by hand; that is where the learning is.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
