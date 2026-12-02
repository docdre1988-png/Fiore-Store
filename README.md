# Fiore’s Store

Catálogo independiente de vestidos y accesorios, con búsqueda, categorías, tallas, bolsa y administración.

## Desarrollo

Ejecutar `npm install` y `npm run dev`. Validar con `npm test` y `npm run build`.

## Nueva base Supabase

1. Crear un proyecto exclusivo para Fiore’s Store.
2. Ejecutar `setup.sql` en ese proyecto nuevo. Crea categorías, productos, permisos de lectura y un bucket de imágenes. No ejecutarlo en una base existente de otra tienda.
3. Configurar en el entorno del servidor las variables de `.env.example`: `FIORE_SUPABASE_URL`, `FIORE_SUPABASE_SERVICE_ROLE_KEY`, `FIORE_ADMIN_USER`, `FIORE_ADMIN_PASSWORD` y opcionalmente `FIORE_SESSION_SECRET` (32 caracteres o más).
4. La clave service-role se introduce directamente en el entorno privado del servidor, nunca en el navegador ni con prefijo VITE_. La arquitectura actual administra productos mediante el servidor; la clave pública por sí sola no habilita esa administración.
5. Abrir `/admin` y crear los productos reales con fotos, precios y tallas.

Las variables DORY_ y las variables genéricas de otras tiendas se ignoran. Las cookies y la bolsa tienen identificadores propios. El catálogo local está vacío, con categorías Vestidos y Accesorios: no contiene productos ni imágenes remotas de la tienda anterior.

## Datos pendientes

Confirmar ciudad, horarios, WhatsApp y productos. Las direcciones proporcionadas ya figuran en el sitio: Jr. Salazar Bondy 125 y Jr. Dos de Mayo 369. El logo original está en `public/logo-fiore.jpeg`. Editar los datos de tienda en `src/store.config.ts`.

La base remota todavía debe crearse y conectarse. Esta adaptación se guarda en el repositorio local; no se ha desplegado.
