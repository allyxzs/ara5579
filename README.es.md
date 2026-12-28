# 🌾 ARA 5579 · Curador · Riego Eficiente

[![CI](https://github.com/allyxzs/ara5579/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5579/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5579/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5579/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5579/)

## Acerca de
Agente local-first y trilingüe para **Riego Eficiente** en el rol de **Curador**. Explora tradiciones, etiqueta e ideas económicas.

- 🌾 Mapa de riego eficiente
- 🌾 Diario de riego eficiente
- 🌾 Preguntas sobre riego eficiente
- 🌾 Próximos pasos en riego eficiente

## Captura
![ARA 5579 screenshot](docs/screenshot.png)

## Demostración
![ARA 5579 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas y sin rastreo. Herramienta educativa: orientación general, sin sustituir organismos oficiales y profesionales.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara5579.cr` with specs in `spec/ara5579_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
