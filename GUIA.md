# Página de Nahin Zagia: cómo publicarla y editarla

Esta carpeta es la página completa:

| Archivo / carpeta | Qué es |
|---|---|
| `index.html` | La página (diseño y funcionamiento). No hace falta tocarlo. |
| `datos/` | Todo el contenido: experiencia, cursos, contacto, etc. |
| `img/` | La foto. |
| `cv/` | El CV para imprimir o guardar en PDF. Se arma solo con los mismos datos. |
| `admin/` | El panel para editar el contenido desde el navegador. |

Todo es gratis. Lo único opcional que se paga es un dominio propio (ej. `nahinzagia.com`), unos US$10–15 por año.

---

## Parte 1: Publicar la página (se hace una sola vez, ~30 minutos)

### 1. Crear la cuenta de GitHub y subir la carpeta
1. Crear una cuenta gratis en https://github.com (con el mail de Nahin).
2. Arriba a la derecha: **+ → New repository**.
   - Nombre: `nahin-zagia-web`
   - Público o privado: cualquiera de los dos funciona.
   - Tocar **Create repository**.
3. En la pantalla siguiente, tocar **uploading an existing file**.
4. Arrastrar **todo el contenido de esta carpeta** (`index.html`, `datos`, `img`, `admin`, `GUIA.md`) y tocar **Commit changes**.
   - Importante: se arrastra lo que está *dentro* de la carpeta, no la carpeta en sí.

### 2. Publicar con Netlify
1. Entrar a https://app.netlify.com y registrarse con **Sign up with GitHub** (misma cuenta).
2. **Add new project → Import an existing project → GitHub**, y elegir `nahin-zagia-web`.
3. Dejar todo en blanco (no hay "build command") y tocar **Deploy**.
4. En un minuto la página queda online en una dirección tipo `https://algo-raro.netlify.app`.
   - En **Project configuration → Change project name** se puede cambiar a `nahinzagia` → `https://nahinzagia.netlify.app`.

### 3. Activar el inicio de sesión del panel
El panel usa la cuenta de GitHub de Nahin para entrar. Hay que conectar GitHub con Netlify:

1. En GitHub: foto de perfil → **Settings → Developer settings → OAuth Apps → New OAuth App**.
   - Application name: `Panel Nahin`
   - Homepage URL: la dirección de la página (ej. `https://nahinzagia.netlify.app`)
   - Authorization callback URL: `https://api.netlify.com/auth/done`
   - Tocar **Register application**. Copiar el **Client ID**, tocar **Generate a new client secret** y copiar el secret.
2. En Netlify, dentro del proyecto: **Project configuration → Access & security → OAuth → Install provider → GitHub**, y pegar el Client ID y el secret.

### 4. Usuario del panel
Ya está configurado con el usuario `NahinZagia` y el repositorio `nahin-zagia-web`. Si algún día cambia el nombre del repositorio, hay que actualizar la línea `repo:` en `admin/config.yml`.

---

## Parte 2: Editar la página (el día a día)

1. Entrar a **`https://(dirección-de-la-página)/admin`** (ej. `https://nahinzagia.netlify.app/admin`).
2. **Iniciar sesión con GitHub**.
3. Elegir qué editar:
   - **Datos generales y contacto**: nombre, foto, teléfono, dirección, perfil, números de la portada.
   - **Experiencia laboral**: tocar **Agregar trabajo**, completar y listo. Se ordenan solos por fecha.
   - **Formación y cursos**
   - **Idiomas y referencias**
4. Tocar **Publicar → Publicar ahora**. En 1 o 2 minutos los cambios aparecen en la página.

### Tips
- **Fechas**: se escriben como `AAAA-MM`. Octubre de 2025 = `2025-10`.
- **Trabajo actual**: activar "¿Sigue trabajando ahí?" y dejar "Hasta" vacío.
- **Filtros**: los botones de la sección Experiencia (Básquetbol, Futsal…) salen de lo que se marque en "Filtros".
- **Logro destacado**: aparece con un trofeo dorado (ej. "Copa Libertadores de Futsal 2026").
- **Cambiar la foto**: en "Datos generales", tocar el campo y subir la foto nueva. Cambia en la web y en el CV.
- **El CV se actualiza solo**: en `https://(dirección-de-la-página)/cv` está siempre al día. Para tener el PDF: tocar **Descargar PDF** y elegir **Guardar como PDF**. Si se agregan muchos trabajos, se achica solo para entrar en una hoja.
- **Referencias**: el teléfono que se cargue sale en la web y en el CV.
- Si algo sale mal, GitHub guarda todas las versiones anteriores: siempre se puede volver atrás.
