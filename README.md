# LBDL RigDesk

Editor independiente y gratuito para gestionar, editar y escuchar presets compatibles con el **Dimehead NAM Player** y su firmware 1.2.0.

## Historia del proyecto

Soy usuario de la pedalera NAM Player de Dimehead desde hace aproximadamente tres años y siempre me ha parecido un producto fantástico. Sin embargo, echaba de menos un editor que me permitiera configurar y organizar mi pedalera de una forma más cómoda desde el ordenador.

De esa necesidad nació LBDL RigDesk. Desde que lo utilizo, he vuelto a disfrutar y a usar mi NAM Player con más ganas. Este proyecto nace del aprecio por la pedalera y del deseo de facilitar su uso a otros miembros de la comunidad.

![Vista general de LBDL RigDesk](docs/screenshots/overview.png)

## Funciones principales

- Apertura y edición de respaldos NPB.
- Importación y escucha de modelos NAM e impulsos IR, con búsqueda rápida de archivos.

![Selección de captura NAM con búsqueda](docs/screenshots/nam-boost-search.png)

![Bloque IR con filtros pasa-altos y pasa-bajos](docs/screenshots/ir.png)

- Integración con el catálogo de TONE3000.
- Ayuda integrada para crear y reconocer la clave pública de TONE3000.
- Edición visual de la cadena y los parámetros del preset.
- Historial de deshacer y rehacer, indicador de cambios y restauración segura.
- Exportación de respaldos compatibles con el pedal.
- Recuperación versionada de la sesión e informe antes de exportar.
- Procesamiento de audio ASIO en Windows.

![Escucha con ASIO](docs/screenshots/listen-asio.png)

## Descargar

> **Versión beta 0.17.1.** [Descargar LBDL RigDesk 0.17.1](../../releases/tag/v0.17.1) (`LBDL-RigDesk-0.17.1-Setup.exe`, Windows x64, unos 215 MB).

El instalador aún no está firmado, así que Windows SmartScreen puede mostrar "editor desconocido". Pulsa **Más información → Ejecutar de todos modos**. Para comprobar que el archivo es el original, ejecuta en PowerShell:

```powershell
Get-FileHash .\LBDL-RigDesk-0.17.1-Setup.exe
```

El resultado debe ser `94D2E4E26B06B04BCC7A92307239AA3A279D251F0A8B287C423F83C8F8E17D39`, el mismo SHA-256 que figura en las [notas de la versión](RELEASE-NOTES-0.17.1.md).

## Primeros pasos

1. Instala LBDL RigDesk y ábrelo.
2. Descarga el firmware 1.2.0 desde Dimehead y selecciónalo en la app (solo la primera vez, para ver los presets de fábrica).
3. Abre un respaldo NPB de tu pedal, edita y exporta.
4. Carga el respaldo en el pedal. **Guarda antes una copia del original.**

## Requisitos

- Windows de 64 bits.
- Microsoft Edge WebView2 Runtime.
- Para trabajar con respaldos del pedal: NAM Player con firmware compatible.

Antes de importar un respaldo modificado en el dispositivo, conserva siempre una copia del respaldo original.

## Firmware oficial

El firmware del NAM Player no se distribuye con LBDL RigDesk. Para utilizar los presets y sonidos de fábrica, descarga la versión 1.2.0 desde la [página oficial de Dimehead](https://www.dimehead.de/firmware/) y selecciónala desde RigDesk. La aplicación comprueba el SHA-256 y el contenido del ZIP antes de guardarlo en el perfil local del usuario.

## Créditos

LBDL RigDesk ha sido concebido, desarrollado e integrado por **LaBuhardillaDelLoco**.

El diseño y el flujo de trabajo de la interfaz están inspirados en la disposición física y la estética del NAM Player de Dimehead.

LBDL RigDesk es un proyecto independiente y no oficial. No está afiliado, patrocinado ni respaldado por Dimehead ni por Neural Amp Modeler. Los nombres, marcas, firmware y componentes de terceros pertenecen a sus respectivos titulares.

## Apoyar el proyecto

Si LBDL RigDesk te resulta útil, puedes [apoyar el proyecto mediante PayPal](https://www.paypal.biz/lbdl123).

## Distribución

Este repositorio contiene documentación y distribuye versiones compiladas mediante GitHub Releases. No contiene el código fuente del programa.

---

## English

LBDL RigDesk is a free, independent editor for managing, editing and auditioning presets compatible with the **Dimehead NAM Player** running firmware 1.2.0.

I have used the Dimehead NAM Player for approximately three years and have always considered it a fantastic product. I did, however, miss having a desktop editor that made configuring and organising the pedal easier. That need led to LBDL RigDesk. Since using it, I have enjoyed and used my NAM Player more than ever. This project comes from an appreciation of the pedal and a desire to make it more convenient for other members of the community.

Official installers are published in this repository's **Releases** section. Always download the latest version and verify the SHA-256 shown in its release notes.

The NAM Player firmware is not distributed with LBDL RigDesk. To use the factory presets and sounds, download version 1.2.0 from the [official Dimehead firmware page](https://www.dimehead.de/firmware/) and select it from RigDesk. The application verifies the ZIP before storing it in the user's local profile.

The interface design and workflow are inspired by the physical layout and aesthetics of the Dimehead NAM Player. LBDL RigDesk is an independent, unofficial project and is not affiliated with, sponsored by or endorsed by Dimehead or Neural Amp Modeler.

This repository contains documentation and distributes compiled releases. It does not contain the application's source code.
