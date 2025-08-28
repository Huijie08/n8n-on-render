# n8n on Render (sin Docker)

Este repo es un esqueleto mínimo para correr **n8n** en Render sin usar Docker ni compilar el monorepo.

## Cómo usarlo

1) **Clona este repo** o súbelo a GitHub.
2) En Render, crea un **Web Service** y conecta el repo.
3) Configura:
   - **Build Command**: `npm ci` (o deja el valor por defecto).
   - **Start Command**: `bash -c "export N8N_PORT=$PORT; npm start"`
4) Crea una base de datos **PostgreSQL** en Render y copia las credenciales al servicio web
   usando las variables del archivo `.env.example` (véase la sección Variables).
5) Añade también estas variables:
   - `N8N_PROTOCOL=https`
   - `N8N_HOST=<tu-servicio>.onrender.com`
   - `N8N_PUBLIC_URL=https://<tu-servicio>.onrender.com/`
   - `N8N_ENCRYPTION_KEY=<cadena aleatoria larga>`
   - `N8N_BASIC_AUTH_ACTIVE=true`
   - `N8N_BASIC_AUTH_USER=admin`
   - `N8N_BASIC_AUTH_PASSWORD=<contraseña fuerte>`
6) Despliega. Cuando Render te asigne la URL, abre el navegador y entra con el usuario/contraseña.

### Notas importantes
- El **plan gratuito** de Render puede "dormir" el servicio tras inactividad. Para 24/7 real,
  considera subir de plan.
- Si tus flujos usan ficheros binarios persistentes, usa almacenamiento externo (p.ej. S3).
- Este proyecto usa el paquete `n8n` desde **npm** (ya compilado), por eso evita el error de memoria
  que aparece al compilar el monorepo completo.
