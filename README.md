# Draftd · web pública

El sitio de [Draftd](https://github.com/LightSideStudio/draftd), la aplicación de fútbol
fantasy de LightSide Studio: <https://lightsidestudio.github.io/draftd-web/>

Son dos cosas distintas en el mismo repositorio, y conviene no confundirlas.

## La portada se escribe a mano

`index.html` y `assets/` son la landing de la aplicación: qué es, las seis mecánicas,
capturas y los enlaces de descarga. Es un único HTML autocontenido, sin build ni
dependencias — se edita y se sube.

Los dos enlaces de descarga viven en una sola línea cada uno, al principio del `<script>`
del final:

```js
var APPSTORE_URL = 'https://apps.apple.com/app/draftd-juega-tu-fantasy/id6801915265';
var APK_URL = '';   // vacío = el botón de Android sale desactivado
```

Mientras `APK_URL` esté vacío, el botón de Android se pinta apagado y la nota dice que
llega en breve. En cuanto haya una release de GitHub con el `.apk`, se pega su URL ahí y
el botón se activa solo, con su ayuda de instalación. **El binario no va en la rama**:
GitHub Pages lo serviría desde el repositorio y engordaría cada clone.

Los assets de `assets/` vienen del repositorio de la aplicación (`assets/logo/`,
`assets/icon.png` y `assets/tienda/`), reescalados para web.

## Las páginas legales se generan

`privacidad.html`, `terminos.html`, `licencias.html`, `confirmado.html` y el índice
`legal.html` **no se editan aquí**. El texto vive en el repositorio de la aplicación
(`src/legal/documentos.ts`), que es el mismo módulo que lee la app en Ajustes → Más →
Legal. Ahí es donde hay que cambiar cualquier cosa:

```bash
npm run legal:web    # regenera docs/
```

y desde ahí se copia a este repositorio. El motivo de que sea así: si fuesen dos textos
separados acabarían diciendo cosas distintas — y el que se queda viejo es siempre el de la
app, que nadie mira.

El generador escribe su índice en `legal.html` justamente para no pisar la portada:
cuando escribía `index.html`, copiar `docs/` encima se llevaba la landing por delante.

## Por qué un repositorio aparte

GitHub Pages no funciona en repositorios privados con plan gratuito, y el de la aplicación
tiene que seguir privado. Aquí sólo hay HTML público.

Contacto: draftd@lightsidestudio.com
