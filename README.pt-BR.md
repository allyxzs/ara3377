# Matemática do dinheiro · Construtor visual · ARA 3377

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Constrói orçamentos e troco visualmente: perímetro, área, cópias e diagonal em qualquer escala.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Constrói orçamentos e troco visualmente: perímetro, área, cópias e diagonal em qualquer escala. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Dobrar o lado quadruplica a área — escale com respeito.
- Perímetro cresce em linha, área cresce em quadrado.
- A margem cobre corte, espaçamento e um erro honesto.
- Desenhe uma vez no papel quadriculado; o olho aprende mais rápido que a fórmula.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:33770> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Lado / raio** = `20.0`
- **Cópias a construir** = `4.0`
- **Escala (%)** = `100.0`
- **Margem (%)** = `15.0`

Saídas:

- **Perímetro (um)**: `80.0`
- **Área (um)**: `400.0`
- **Área total com margem**: `1840.0`
- **Diagonal**: `28.28`

```console
$ ./bin/ara3377 demo
Money Math Visual Builder
{"agent": "ara3377", "name": "Money Math Visual Builder", "inputs": [20.0, 4.0, 100.0, 15.0], "result": [80.0, 400.0, 1840.0, 28.28]}
$ ./bin/ara3377 calculate 20.0 4.0 100.0 15.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3377","port":33770}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

É um auxílio lúdico de aprendizagem: as fórmulas são exatas para o modelo mostrado (passos aritméticos, ajuste quadrático de padrão, geometria de quadrado/círculo), mas padrões reais podem quebrar o modelo. Probabilidade aqui é para dados, moedas e brincadeira em sala — nunca dica de aposta. Confira resultados surpreendentes à mão; é aí que mora o aprendizado.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
