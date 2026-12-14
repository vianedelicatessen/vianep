# VIANE DELICATESSEN — Estado del proyecto y guía de despliegue

## Qué hay en esta entrega
| Archivo | Para qué sirve |
|---|---|
| `app.py` | Servidor principal (Flask). Pedidos, catálogo, login por roles, caché, réplica de lectura. |
| `viane_extras.py` | Afiliados (solicitud), reembolsos, pagos a vendedores, PayPal/Apple Pay/Google Pay, textos legales, Google Shopping, factura. |
| `afiliados_bp.py` + `templates/afiliados/*.html` | **Portal de afiliados**: enlace de acceso por correo, login con access/refresh token (7 días), coronas y comisiones, catálogo en vivo, copiar imagen + enlace, retiros. |
| `inventario.py` | **Inventario** (pestaña dentro de «Gastos y costos») y **Pérdidas** (sección del panel). |
| `infra.py`, `worker.py` | **Arquitectura**: caché (Redis/memoria), réplica de lectura, cola de correos/tareas, mantenimiento. |
| `index.html` | Toda la web y el panel (un solo archivo, como antes). Va en `templates/index.html` del repositorio. |
| `supabase_tablas_nuevas.sql` | Tablas e índices nuevos (OPCIONAL: la app los crea sola al arrancar). |
| `supabase_particionar_orders.sql` | Particionado mensual de pedidos (OPCIONAL, **no probado en una base real**: pruébalo primero en una copia). |
| `supabase_arquitectura.sql` | Funciones para crear/borrar particiones + índices + cola. |

## Cómo subirlo (5 pasos)
1. En GitHub, reemplaza/añade: `app.py`, `viane_extras.py`, `afiliados_bp.py`, `inventario.py`, `infra.py`, `worker.py`, `templates/index.html` y la carpeta `templates/afiliados/` completa.
2. Vercel → Settings → Environment Variables (las marcadas * son nuevas y recomendadas):
   - Ya las tienes: `DATABASE_URL`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `SECRET_KEY`, `PAYPAL_CLIENT_ID`, `PAYPAL_CLIENT_SECRET`, `SMTP_USER`, `SMTP_PASSWORD`.
   - `ORDER_NOTIFY_EMAIL`* (opcional; por defecto `vianedelicatessen@gmail.com`: recibe un correo por cada pedido nuevo).
   - `SITE_URL`* = `https://www.vianedelicatessen.com` (dominio único: portal, registro y enlaces de correos).
   - `CRON_SECRET`* (cualquier texto largo y secreto) — protege los cron y el worker.
   - `RESEND_API_KEY`* y `RESEND_FROM`* (opcional; si no, se usa tu SMTP).
   - `UPSTASH_REDIS_REST_URL` y `UPSTASH_REDIS_REST_TOKEN`* (opcional; caché compartida. Sin ellas usa memoria).
   - `DATABASE_REPLICA_URL`* (opcional; réplica de lectura de Supabase).
   - `QSTASH_TOKEN`* (opcional; despierta al worker al instante en Vercel).
   - `AFI_ACCESS_TTL` (segundos del access token, por defecto 900) y `AFI_REFRESH_DAYS` (por defecto 7).
   - `JWT_SECRET` (opcional; si no, usa `SECRET_KEY`).
3. Correos y tareas en segundo plano: **no necesitas nada más** (en Vercel gratis se envían justo al terminar de responder, como antes). Si quieres que sean 100 % asíncronos, agrega `QSTASH_TOKEN` (gratis en upstash.com) o, en plan Pro, un cron por minuto.
   Para los avisos diarios agrega en `vercel.json` (**máximo 2 crons y diarios en el plan gratis**; un cron cada minuto haría fallar el despliegue en ese plan):
```json
{ "crons": [
  { "path": "/api/maintenance/run",            "schedule": "0 6 * * *"  },
  { "path": "/afiliados/api/cron/inactividad", "schedule": "0 14 * * *" }
] }
```
   (Solo plan Pro: agrega `{ "path": "/api/worker/run", "schedule": "* * * * *" }`.)
   **Dominio único:** en Vercel → Domains deja `www.vianedelicatessen.com` como principal y `vianedelicatessen.com` redirigiendo a él; define `SITE_URL=https://www.vianedelicatessen.com`. El portal de afiliados, el registro y los enlaces de los correos viven en ese mismo dominio (`/afiliados/...`) y la app además redirige el dominio sin www.
4. **Redeploy**. Al arrancar, la app crea sola las tablas e índices nuevos.
5. Entra al panel: verás **Pérdidas**, **Mensajes afiliados**, **Tema de temporada**, **Tienda**, **Analítica**, **Personal** (solo la cuenta principal) y, dentro de «Gastos y costos», la pestaña **Inventario**.

## Qué se probó (y cómo)
- Antes de los últimos retoques: 103 pruebas de servidor (base de datos simulada) y 79 en navegador real (Chromium): panel, portal de afiliados con portapapeles real, inventario, pérdidas, pantalla principal, tokens, caché, cola y réplica.
- Después de los últimos retoques (dominio único, correo de cada pedido al negocio, correos en Vercel gratis, CSV seguro, colores por módulo): pruebas dirigidas, todas en verde.
- Comparación contra la versión anterior: mismas respuestas, mismos correos y mismas consultas SQL (salvo las optimizaciones previstas).

## Lo que NO se pudo probar aquí (hazlo tú una vez publicado)
- **Contra Supabase real**: ninguna consulta SQL se ejecutó en un Postgres real (no había uno disponible). Revisa el primer arranque en los logs de Vercel.
- **Apple Pay / Google Pay**: requieren activarlos en tu cuenta de PayPal y, para Apple Pay, registrar el dominio. No se probaron con PayPal real.
- **Google AdSense**: depende de que Google apruebe el sitio.
- **Particionado de pedidos**: script entregado con reversa, pero SIN probar en una base real. Es opcional; no lo ejecutes sin probarlo en una copia.
- **Correos reales** (SMTP/Resend) y **Redis/QStash reales**: solo probados con simulaciones.

## Pruebas de humo recomendadas tras publicar
1. Crear un pedido de prueba → ver su seguimiento → cambiar su estado en el panel (si dejó correo, le debe llegar el aviso).
2. Aprobar un afiliado de prueba con un correo tuyo → abrir el enlace → crear contraseña → ver el panel → «Copiar imagen y enlace».
3. Inventario: «Gastos y costos» → Inventario → Iniciar inventario → registrar una entrada → ver el kardex.
4. Pérdidas: registrar una pérdida de un insumo con «Descontar del inventario» → ver que baja el stock.
