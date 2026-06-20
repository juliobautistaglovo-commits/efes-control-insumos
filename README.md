# EFES · Control de Insumos — App multiplataforma

Con este proyecto, el mismo dashboard que ya venías usando se convierte en:

- **App instalable en el celular** (Android e iPhone) — PWA, vía GitHub Pages.
- **App de escritorio para Windows** (`.exe`) — instalador real, compilado automáticamente.
- **App de escritorio para Mac** (`.dmg`) — instalador real, compilado automáticamente.

Todo desde el mismo código, sin que vos ni nadie del equipo necesiten una Mac, Xcode, ni cuentas de desarrollador pagas. GitHub hace el trabajo pesado gratis.

---

## ⚠️ Importante: cómo funcionan los datos acá

Cada instalación (cada celular, cada PC) **guarda sus propios datos en ese dispositivo** — ya no comparten el mismo storage de Claude. Esto significa:

- Si el encargado de Patagonia carga datos desde su celular, esos datos quedan guardados *en ese celular*. No los ves automáticamente vos ni los demás locales.
- Para tener una visión unificada de los 12 locales, **el flujo sigue siendo exportar e importar Excel**, igual que ya veníamos haciendo: cada local exporta su jornada (o semana) y te la manda — vos importás todos esos archivos en tu propia instancia para consolidar.
- Lo que sí mejora: dentro de cada dispositivo, los datos **ya no se pierden nunca** al cerrar la app (antes dependía de tener la conversación de Claude abierta).

Si más adelante querés que los 12 locales escriban a una misma base en tiempo real (sin pasar por Excel), eso es un proyecto aparte (necesita un servidor o una Google Sheet central) — lo podemos armar cuando quieras.

---

## Paso 1 — Crear el repositorio en GitHub (5 minutos, gratis)

1. Si no tenés cuenta, creá una en [github.com](https://github.com/signup) (gratis).
2. Arriba a la derecha, tocá el **+** → **New repository**.
3. Nombre: `efes-control-insumos`. Dejalo **Public** (necesario para que GitHub Pages sea gratis) o **Private** si tenés plan que lo permita. Click **Create repository**.
4. En la página del repo recién creado, tocá **uploading an existing file** (link que aparece en el medio de la página).
5. Arrastrá **todos los archivos y carpetas** de este proyecto (toda la carpeta `efes-app`, manteniendo la estructura de subcarpetas `web/`, `electron/`, `.github/`). Si el navegador no te deja arrastrar carpetas completas, subilas una por una — GitHub respeta las subcarpetas.
6. Click **Commit changes**.

## Paso 2 — Activar GitHub Pages (para la app del celular)

1. En el repo, andá a **Settings** → **Pages** (menú de la izquierda).
2. En "Build and deployment" → **Source**, elegí **GitHub Actions**.
3. Listo — no hace falta nada más, el workflow que ya está en `.github/workflows/deploy-pages.yml` se encarga solo.
4. Andá a la pestaña **Actions** del repo y esperá a que termine el workflow "Publicar la app web (PWA) en GitHub Pages" (1-2 minutos, ícono verde ✅ cuando termina).
5. Tu URL va a ser: `https://TU-USUARIO.github.io/efes-control-insumos/`

## Paso 3 — Instalar la PWA en cada celular

**Android (Chrome):** abrir la URL del Paso 2 → tocar el menú ⋮ → **Instalar app** (o **Agregar a pantalla de inicio**).

**iPhone (Safari):** abrir la URL → tocar el ícono de compartir (cuadrado con flecha) → **Agregar a inicio**.

Queda un ícono igual a una app nativa, abre en pantalla completa, y funciona sin internet una vez instalada.

## Paso 4 — Conseguir los instaladores de Windows y Mac

1. Apenas subiste los archivos en el Paso 1, el workflow "Build desktop installers" ya arrancó solo. Andá a la pestaña **Actions**.
2. Esperá a que termine (10-15 minutos la primera vez, compila en una PC con Windows real y una Mac real, ambas de GitHub).
3. Click en el run que terminó → abajo de todo vas a ver dos archivos para descargar: **windows-installer** y **mac-installer** (vienen comprimidos en .zip, así es como los entrega GitHub).
4. Descomprimí y vas a encontrar el `.exe` (Windows) o `.dmg` (Mac) — se lo pasás a cada local por mail, Drive, o como prefieras, y lo instalan haciendo doble clic como cualquier programa.

### Nota sobre "Windows protegió tu PC" / "Mac no puede verificar el desarrollador"

Como estos instaladores no están firmados con un certificado pago (cuestan unos US$200-400/año), Windows y Mac van a mostrar una advertencia la primera vez. Se resuelve así:
- **Windows:** click en "Más información" → "Ejecutar de todas formas".
- **Mac:** click derecho sobre la app → **Abrir** → confirmar en el cuadro de diálogo (solo la primera vez).

Si en algún momento querés evitar esa advertencia para todo el equipo, se puede comprar un certificado de firma de código y lo agregamos al workflow — es un paso opcional para más adelante.

## Paso 5 — Actualizaciones futuras

Cada vez que quieras subir una mejora del dashboard: actualizás el archivo `web/index.html` en GitHub (botón de lápiz ✏️ para editar, o volvés a subir el archivo) y los dos workflows se disparan solos — la PWA se actualiza en todos los celulares la próxima vez que la abran con internet, y quedan nuevos instaladores de Windows/Mac listos en Actions.

---

## Estructura del proyecto

```
efes-app/
├── web/              → la app (PWA): HTML, manifest, service worker, íconos
├── electron/          → wrapper de escritorio (Windows/Mac)
├── package.json       → configuración de compilación (electron-builder)
└── .github/workflows/ → compila Windows+Mac y publica la PWA, automático
```
