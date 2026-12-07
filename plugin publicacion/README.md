# Plugin iw-crear-post

Plugin de Claude para escribir y publicar posts en el blog de interpretingWorks (https://hello.interpreting.works/blog/) desde claude.ai.

El archivo `iw-crear-post.plugin` es un zip que contiene:

| Archivo | Para qué sirve |
|---|---|
| `.claude-plugin/plugin.json` | Nombre, descripción y versión del plugin |
| `skills/iw-crear-post/SKILL.md` | Instrucciones que sigue Claude para redactar y publicar |
| `README.md` | Guía de uso |

> **El plugin no contiene la clave de publicación y no hay que agregarla.** La clave es el valor de `PUBLISH_API_SECRET` configurado en Vercel. Cada persona la guarda por su cuenta (por ejemplo, en un gestor de contraseñas) y Claude la pide al momento de publicar.

## Requisitos

- Una cuenta de claude.ai con **plugins** y **ejecución de código** habilitados. En planes Team o Enterprise, puede que esto lo tenga que activar un administrador.
- La clave de publicación (`PUBLISH_API_SECRET`). Pedísela a quien administra el proyecto en Vercel.
- Solo si vas a publicar con una imagen adjunta: una cuenta de GitHub conectada a Claude que pueda escribir en `ARA-Business-Intelligence/interpreting-works`.

## Instalación

### 1. Descargar el plugin

Descargá `iw-crear-post.plugin` de esta carpeta del repo. En GitHub: abrí el archivo y tocá **Download raw file**.

### 2. Subirlo a claude.ai

1. En claude.ai, desde el navegador, abrí **Configuración > Plugins**.
2. Subí el archivo `iw-crear-post.plugin`.
3. Verificá que el plugin aparezca en la lista y esté activado.

### 3. Habilitar el acceso al sitio (una sola vez)

Claude publica llamando a `https://hello.interpreting.works/api/publish-post/` desde su entorno de ejecución de código. Por defecto, ese entorno no puede conectarse a cualquier dominio:

1. Abrí **Configuración > Capacidades**.
2. En **Crear y editar archivos**, activá **Usar internet al crear archivos**.
3. En **Sitios web permitidos**, tocá **Administrar**, agregá `hello.interpreting.works` y guardá.

No hay que confundirlo con **Permisos de sitios**, que es solo para el navegador.

### 4. Probar

Abrí un chat nuevo y escribí:

```
/iw-crear-post Un post corto de prueba sobre ASL interpreting
```

Claude va a mostrarte un borrador y preguntar **"¿Lo publico?"**. Si contestás que sí, el post queda visible en el sitio público. Para borrar un post de prueba, eliminá `src/content/blog/<slug>.md` del repo.

## Uso

1. Escribí `/iw-crear-post` seguido del tema o del texto. Si querés imagen de portada, adjuntá el archivo o pasá una URL pública (jpg, png o webp).
2. Revisá el borrador (sale en inglés) y pedí los cambios que quieras.
3. Cuando esté bien, respondé **"sí"**. Sin esa confirmación no se publica nada.
4. Cuando Claude te pida la clave de publicación, pasásela.
5. En uno o dos minutos, cuando termina el deploy en Vercel, vas a recibir el link del post.

Para más detalle, pedile `/iw-crear-post help` a Claude.

## Cómo funciona

```
Claude (claude.ai) ──POST + clave──▶ /api/publish-post (Vercel)
                                          │ commit con GITHUB_TOKEN
                                          ▼
                     ARA-Business-Intelligence/interpreting-works (main)
                                          │ push
                                          ▼
                               Vercel redeploya el sitio
```

El endpoint está en `src/pages/api/publish-post.ts`. Necesita dos variables de entorno en Vercel (Production):

| Variable | Qué es |
|---|---|
| `PUBLISH_API_SECRET` | La clave que tiene que mandar quien publica (`Authorization: Bearer ...`) |
| `GITHUB_TOKEN` | Un fine-grained token con **Contents: Read and write** sobre `ARA-Business-Intelligence/interpreting-works` |

Si cambiás cualquiera de las dos, hacé **Redeploy** de producción en Vercel.

## Problemas frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| Error de red, `000` o `403` del proxy | El sandbox no tiene permitido `hello.interpreting.works` | Revisá el paso 3 de la instalación |
| `401 Unauthorized` | La clave es incorrecta | Pedí la clave vigente a quien administra Vercel |
| `500 env vars missing` | Faltan las variables en Vercel o no se hizo Redeploy | Cargalas en Production y hacé Redeploy |
| `500 GitHub API 401/403/404` | El `GITHUB_TOKEN` venció o no tiene permisos | Generá un token nuevo, cargalo en Vercel y hacé Redeploy |

## Limitaciones

- Los posts salen con la fecha del día. No se pueden guardar borradores ni programar publicaciones.
- Si se publica un título que ya existe, el post anterior **se sobrescribe**. El skill lo revisa antes de publicar.
- El endpoint no edita ni borra posts. Para eso hay que modificar `src/content/blog/<slug>.md` en el repo.

## Actualizar el plugin

Descomprimí `iw-crear-post.plugin`, editá los archivos, subí la versión en `.claude-plugin/plugin.json` y volvé a comprimir el **contenido** de la carpeta (no la carpeta en sí):

```bash
mkdir iw-crear-post && cd iw-crear-post
unzip ../iw-crear-post.plugin
# ... editar ...
zip -r ../iw-crear-post.plugin . -x '.DS_Store'
```

Después volvé a subirlo en claude.ai desde **Configuración > Plugins**.
