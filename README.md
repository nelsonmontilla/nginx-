# Nginx 4.1 — Servidor Web y Reverse Proxy Endurecido

Distribución portable de **Nginx para Windows** configurada como punto de entrada único (puertos `80` y `8080`) para servir el frontend compilado (`../frontend-4.1/dist`) y actuar como *reverse proxy* de seguridad frente al backend Node.js (`http://127.0.0.1:5000`).

---

## 1. Configuración y Protecciones Aplicadas (`conf/nginx.conf`)

1. **Entrega SPA y Enrutamiento**:
   - `root "../frontend-4.1/dist";` con directiva `try_files $uri $uri/ /index.html;` para soportar la carga y navegación del cliente React compilado con compresión `gzip` habilitada.

2. **Reverse Proxy hacia el Backend (`/api/`)**:
   - Reenvía el tráfico `/api/` a `http://127.0.0.1:5000/api/` preservando `Host`, `X-Real-IP`, `X-Forwarded-For` y `X-Forwarded-Proto` para que el backend identifique correctamente la IP real del cliente.

3. **Mitigación de Fuerza Bruta y Abuso (*Rate Limiting*)**:
   - `auth_limit` (`10r/m`, `burst=5 nodelay`) aplicado sobre `^/api/auth/(login|registro)$`, respondiendo `429 Too Many Requests` al superar el umbral.
   - `api_limit` (`120r/m`, `burst=30 nodelay`) aplicado al bloque general `/api/`.

4. **Endurecimiento HTTP (*Hardening*)**:
   - `server_tokens off;` para ocultar el número de versión de Nginx en cabeceras y páginas de error.
   - `client_max_body_size 5M;` para limitar el tamaño máximo de carga útil entrante.
   - Cabeceras de seguridad activas con `always`:
     - `X-Frame-Options: SAMEORIGIN`
     - `X-Content-Type-Options: nosniff`
     - `Referrer-Policy: strict-origin-when-cross-origin`
     - `Permissions-Policy: geolocation=(), microphone=(), camera=()`

---

## 2. Comandos Útiles (PowerShell)

Desde la carpeta `nginx-`:

```powershell
# Validar sintaxis de conf/nginx.conf
.\nginx.exe -t

# Iniciar Nginx
.\nginx.exe

# Recargar configuración en caliente sin cortar conexiones
.\nginx.exe -s reload

# Detener Nginx rápidamente
.\nginx.exe -s stop
```
