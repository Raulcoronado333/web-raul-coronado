# Portafolio — Raúl Coronado

Sitio estático (HTML/CSS/JS puro, sin frameworks) servido con Nginx en Docker y desplegado en Coolify.

## Estructura

```
public/          # El sitio estático
  index.html
  css/styles.css
  js/main.js
Dockerfile       # nginx:alpine + sitio
nginx.conf       # gzip, cache y cabeceras de seguridad
cv.md            # Fuente del contenido (no se incluye en la imagen)
```

## Desarrollo local

No hay build. Abre `public/index.html` en el navegador, o sirve la carpeta:

```sh
# Con Python
python -m http.server 8000 -d public

# O con Docker (igual que producción)
docker build -t portafolio .
docker run --rm -p 8080:80 portafolio
```

Luego visita http://localhost:8000 (o :8080 con Docker).

## Despliegue en Coolify

1. Sube este repositorio a GitHub/GitLab.
2. En Coolify: **+ New Resource → Public/Private Repository** y selecciona el repo.
3. **Build Pack:** `Dockerfile` (lo detecta automáticamente al estar en la raíz).
4. **Port:** `80`.
5. Asigna tu dominio en **Domains** — Coolify gestiona el certificado TLS automáticamente.
6. Deploy. Cada push a la rama configurada redespliega si activas **Auto Deploy** (webhook).

El `HEALTHCHECK` del Dockerfile permite que Coolify marque el contenedor como *healthy*.
