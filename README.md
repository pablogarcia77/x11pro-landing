# X11PRO · landing comercial

Sitio estático Astro para `https://www.x11pro.net/`. Es independiente de `deporte-landing/`, que muestra los datos públicos de un torneo/tenant. No necesita API ni JavaScript en el navegador. Usa el rojo coral `#FF533E`, blanco y negro de la referencia visual compartida. El hero representa la página pública de Liga Los Amigos con nombres de equipos tomados de la referencia; no es una captura ni muestra datos en tiempo real. `public/logo-x11pro.svg` es una recreación vectorial de la imagen del logo compartida en el chat, no el archivo original: reemplazarlo por el arte final si se dispone de él.

## Desarrollo

Requiere Node.js 22.19+ y npm.

```bash
cd x11pro-landing
npm ci
npm run dev
```

Abrir `http://localhost:4322/`. Para comprobar el artefacto estático:

```bash
npm run build
npm run preview
```

El contenido publicado está en `dist/`. El origen canónico y la URL de Open Graph están configurados para `https://www.x11pro.net/`.

## Contacto y publicación

Todos los llamados a la acción abren un correo a `contacto@x11pro.net`. **Antes de publicar**, crear/verificar ese buzón o establecer `PUBLIC_CONTACT_EMAIL` con un buzón operativo al ejecutar `npm run build`:

```bash
PUBLIC_CONTACT_EMAIL=ventas@tu-dominio.com npm run build
```

El correo queda embebido en el HTML generado: cambiarlo requiere recompilar. Cada push a `main` compila la landing en GitHub Actions y la publica con el runner `x11pro-landing` de DietPi en `/var/www/html/deporte/x11prolanding/`; sólo se sincroniza esta carpeta. Las notificaciones requieren los secrets `TELEGRAM_BOT_TOKEN` y `TELEGRAM_CHAT_ID` en este repositorio; sin ellos se omiten. Nginx sirve el sitio para `x11pro.net` y `www.x11pro.net` en HTTP. Para publicar ambos por HTTPS, DNS debe apuntar al origen público (o a un proxy como Cloudflare) y el certificado debe cubrir los dos hosts. El dominio raíz no puede usar una IP privada en DNS público. El workflow no configura DNS ni TLS.
