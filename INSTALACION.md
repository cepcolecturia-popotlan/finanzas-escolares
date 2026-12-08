# Guía de instalación

Use **la cuenta Gmail genérica del centro** en todos los pasos. Tiempo estimado: 45 a 60 minutos.
No comparta contraseñas con nadie, incluido quien ayude con la instalación.

## 1. Google Sheet y servidor (Apps Script)

1. Entre a Google Sheets y cree una hoja nueva llamada **Finanzas Escolares**. No la comparta con nadie.
2. Menú **Extensiones > Apps Script**.
3. Borre el contenido de `Code.gs`, pegue todo el contenido de `apps-script/Codigo.gs` y guarde (icono del disquete).
4. En **Configuración del proyecto** (engranaje), cambie la **zona horaria** a `(GMT-06:00) Central Time - El Salvador` (o `America/El_Salvador`).
5. En el editor, elija la función `configurarHoja` en la barra superior y presione **Ejecutar**.
   Google pedirá permisos: elija su cuenta, **Avanzado > Ir a (proyecto) > Permitir**. Es normal que diga "app no verificada": el script es suyo.
6. Vuelva a la hoja. Se crearon las pestañas. Abra **Usuarios** y escriba los correos reales:

| Correo | Nombre | Rol | Activo |
|---|---|---|---|
| (correo institucional del Director) | Nombre | Director | SI |
| (gmail de la Secretaria) | Nombre | Secretaria | SI |

El Rol debe decir exactamente `Director` o `Secretaria`. Para quitar un acceso, cambie Activo a `NO`.

## 2. Inicio de sesión (Google Cloud)

1. Entre a `console.cloud.google.com` y cree un proyecto llamado `finanzas-escolares`.
2. Abra **APIs y servicios > Pantalla de consentimiento de OAuth** (o *Google Auth Platform*).
   Tipo de usuario **Externo**, nombre de la app "Finanzas Escolares", correo de soporte y de contacto: el de la cuenta genérica.
   Después **publique la app** (estado *En producción*). Solo usa permisos básicos de inicio de sesión y no requiere verificación.
   Si la deja en *Prueba*, solo podrán entrar los correos agregados como usuarios de prueba.
3. **Credenciales > Crear credenciales > ID de cliente de OAuth > Aplicación web**.
   En **Orígenes autorizados de JavaScript** agregue `https://SU-USUARIO.github.io` (sin barra final ni nombre del repositorio).
   No necesita URI de redireccionamiento.
4. Copie el **ID de cliente** (termina en `.apps.googleusercontent.com`).
5. En Apps Script, reemplace el valor de `CLIENT_ID` (primeras líneas de `Codigo.gs`) y guarde.

## 3. Publicar el servidor

1. En Apps Script: **Implementar > Nueva implementación > Aplicación web**.
2. **Ejecutar como: Yo**. **Quién tiene acceso: Cualquier persona**.
   (La seguridad no depende de esto: cada solicitud exige un inicio de sesión válido y un correo activo en Usuarios.)
3. Implementar y autorizar. Copie la **URL de la aplicación web** (termina en `/exec`).
4. Cada vez que cambie el código: **Implementar > Administrar implementaciones > editar (lápiz) > Versión: Nueva versión > Implementar**. La URL no cambia.

## 4. Publicar la aplicación (GitHub Pages)

1. En `config.js` pegue la URL `/exec` en `API` y el ID de cliente en `CLIENT_ID`.
2. Suba al repositorio: `index.html`, `config.js`, `README.md`, `INSTALACION.md`, `.gitignore`, `apps-script/` y `pruebas/`.
   **No suba PDFs, Excel ni datos de estudiantes.**
3. En el repositorio: **Settings > Pages > Source: Deploy from a branch > main / (root) > Save**.
4. Espere 1 a 2 minutos. La dirección será `https://SU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`.

## 5. Primer uso (con el Director)

1. Abra la dirección e inicie sesión.
2. **Mantenimiento**: nombre corto de la cuenta bancaria, fondo fijo de caja chica y saldos iniciales (efectivo, caja chica, banco).
3. **Estudiantes**: cargue los PDF de SIGES, uno por grado y sección. Revise la vista previa antes de confirmar.
4. Registre un recibo de prueba y anúlelo con motivo para verificar el flujo. (Los registros nunca se borran.)

## 6. Seguridad y respaldo

- La Sheet contiene datos de menores: que solo la vea la cuenta genérica. No la comparta ni la descargue sin necesidad.
- Active la verificación en dos pasos en la cuenta genérica y deje recuperación con un teléfono y correo del centro.
- Haga una copia mensual (Archivo > Hacer una copia) guardada en un lugar controlado por el centro.
- Si alguien deja el cargo, cambie su Activo a `NO` en la hoja Usuarios.
- No edite a mano las pestañas de datos: use la app. La bitácora registra quién hizo cada cambio hecho desde la app.

## Problemas frecuentes

| Mensaje | Causa y solución |
|---|---|
| "Su cuenta (...) no está autorizada" | El correo no está en Usuarios, Activo no es SI, o el Rol está mal escrito. |
| Error 400 `origin_mismatch` al iniciar sesión | Falta el origen `https://SU-USUARIO.github.io` en el ID de cliente (paso 2.3). |
| "Sesión no válida o vencida" | El `CLIENT_ID` de `config.js` y el de `Codigo.gs` no coinciden, o pasó más de una hora: inicie sesión de nuevo. |
| "No hay conexión con el servidor" | La URL `/exec` está mal, o la implementación no tiene acceso "Cualquier persona". |
| Cambié el código y no se nota | Falta publicar una **nueva versión** de la implementación (paso 3.4). |
| El correo de la Secretaria no entra | Debe escribirse en Usuarios igual a su cuenta de Google (sin espacios). |
