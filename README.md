# Afip.js — fork

Este fork sale de la versión **0.7.10** de [@afipsdk/afip.js](https://github.com/AfipSDK/afip.js) (commit [`d9c4c32`](https://github.com/AfipSDK/afip.js/commit/d9c4c32)).

**Este fork se conecta directo a los Web Services de AFIP** (`wsaa.afip.gov.ar` / `wsaahomo.afip.gov.ar`) y **no** usa la API de Afip SDK (`app.afipsdk.com`): se eliminó toda la telemetría y el reporte de eventos hacia sus servidores.

> **⚠️ TODO — Pendiente de prueba de integración**
>
> En esta versión se actualizaron las dependencias a sus últimas versiones (incluido un salto de versión mayor en `soap` 0.24 → 1.x) y se eliminó la telemetría (Mixpanel). Los tests de humo locales pasan (carga de la librería e interpretación de los WSDL), pero **aún falta verificar el comportamiento real contra los servidores de AFIP** (por ejemplo, una solicitud de TA contra WSAA y una operación de facturación en el entorno de homologación) antes de considerar esta versión estable.
