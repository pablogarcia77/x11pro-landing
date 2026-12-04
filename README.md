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

El correo queda embebido en el HTML generado: cambiarlo requiere recompilar. Publicar el contenido de `dist/` en el servidor estático del dominio `www.x11pro.net`, configurar DNS y HTTPS para ese host y redirigir `x11pro.net` a `https://www.x11pro.net/` en el servidor. Este proyecto no configura DNS, TLS ni despliegue automático.
