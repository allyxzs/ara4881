# Organizador de Armario Cápsula · ARA 4881

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4881/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4881/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Organizador de Armario Cápsula logo">

**Organizador de armario cápsula con fichas, colecciones, registros y reparto de responsabilidades.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Organizador de armario cápsula con fichas, colecciones, registros y reparto de responsabilidades. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Todo en su gancho: etiqueta tejidos, patrones y mercería una vez y la preparación deja de comerse la primera media hora en la máquina.
- Una cápsula es paleta más proporciones: elige dos neutros, un acento, y verifica que cada parte superior funcione con al menos tres inferiores antes de quedarse.
- El progreso es información, no presión: una semana de costura más lenta es un dato para el plan, y el descanso de manos y ojos va antes que la prisa por la prueba.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu armario, tus medidas corporales o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:48810> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Elementos por organizar (piezas del armario cápsula)** = `28.0`
- **Ya organizados** = `7.0`
- **Organizados por semana** = `2.0`
- **Semanas disponibles** = `7.0`

Salidas:

- **Falta organizar**: `21.0`
- **Necesario por semana**: `3.0`
- **Proyección de organizados**: `21.0`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara4881 demo
Capsule Wardrobe Organizer
{"agent": "ara4881", "name": "Capsule Wardrobe Organizer", "inputs": [28.0, 7.0, 2.0, 7.0], "result": [21.0, 3.0, 21.0, 25.0]}
$ ./bin/ara4881 calculate 28.0 7.0 2.0 7.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara4881","port":48810}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tu armario y tus medidas corporales nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo, y las medidas corporales quedan solo en este dispositivo. Respeta los derechos de patrones y diseños; usa patrones comerciales bajo su licencia. Una cápsula es paleta más proporciones: elige dos neutros, un acento, y verifica que cada parte superior funcione con al menos tres inferiores antes de quedarse.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (48xx · Moda, Textil y Vestuario).
