# Seguridad del sitio

- Sitio estático (HTML, CSS y JS propios), sin backend, formularios, cookies ni analítica.
- Superficie: archivos servidos por Vercel sobre HTTPS. El contacto sale a WhatsApp o mail.
- Headers en `vercel.json`: CSP con origen propio para scripts e imágenes, `frame-ancestors` en ninguno, `nosniff`, `Referrer-Policy` y `Permissions-Policy`. HSTS lo agrega Vercel.
- Las demos corren en el navegador con datos ficticios. La del checklist guarda en `localStorage`.
- Desvíos: `exceptions.md`.
