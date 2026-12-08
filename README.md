# Finanzas Escolares

Sistema interno de ingresos y egresos de un centro escolar.

- `index.html`: aplicación (se publica con GitHub Pages).
- `config.js`: URL de la API y ID de cliente de Google (valores públicos, sin claves secretas).
- `apps-script/Codigo.gs`: servidor (Google Apps Script) vinculado a la Google Sheet.
- `pruebas/`: pruebas automáticas del servidor (`node pruebas/backend.test.js`).
- `INSTALACION.md`: guía paso a paso.

**Este repositorio no debe contener datos de estudiantes ni PDFs de SIGES.** Los datos viven solo en la Google Sheet.
