# Tapicería · Estimador de lote · ARA 3291

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Estima rendimiento, pérdidas y material por pieza terminada en un lote de tapicería.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Estima rendimiento, pérdidas y material por pieza terminada en un lote de tapicería. La demo es offline y determinista: misma entrada, misma salida, siempre.

- El lote esconde sus pérdidas hasta el final; inclúyelas desde el inicio.
- Mide la pérdida real en tres lotes y luego confía en tu número.
- El material por pieza decide si el precio funciona.
- Segundas y muestras no son pérdida si tienen destino.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:32910> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Material en el lote (m²)** = `10.0`
- **Piezas terminadas por unidad** = `1.0`
- **Tasa de pérdida (%)** = `17.0`
- **Precio por unidad de espuma y tela** = `36.0`

Salidas:

- **Piezas terminadas**: `8.0`
- **Material por pieza**: `1.25`
- **Costo de material por pieza**: `45.0`
- **Piezas perdidas**: `2.0`

```console
$ ./bin/ara3291 demo
Upholstery Batch Estimator
{"agent": "ara3291", "name": "Upholstery Batch Estimator", "inputs": [10.0, 1.0, 17.0, 36.0], "result": [8.0, 1.25, 45.0, 2.0]}
$ ./bin/ara3291 calculate 10.0 1.0 17.0 36.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3291","port":32910}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Es una ayuda de planificación, no sustituye la experiencia de taller: rendimientos, pérdidas y precios son tus entradas, y el material real varía. Verifica las cifras críticas con una pieza de prueba antes de comprometer material caro. La moneda no tiene unidad: usa la tuya.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (32xx · Crafts, Tools & Manual Making).
