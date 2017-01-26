### Qué sacamos en limpio del envío de blog [Next.js en la página de Zeit](https://zeit.co/blog/next)?

Hay varias secciones, sacamos en limpio lo más importante de cada una, y agregamos conclusiones.

* Background
* Zero setup. Use the filesystem as an API
* Only JavaScript. Everything is a function
* Automatic server rendering and code splitting
* Data fetching is up to the developer
* Anticipation is the key to performance
* Simple deployment

#### Background

Express and Jade on the backend with jQuery on the front end (different libraries) 

> was really no better than, say, PHP's. In many ways, PHP was actually more suited for the "server rendering of HTML" job. Prior to async/await, it was difficult to query data services in JS. Catching and limiting errors to the scope of the request/response was also notoriously difficult.

La función de rendering pura (**pure render function**: hace rendering en base a los datos presentes en un instante de tiempo) fue importante, pero por si sólo no superaba los sistemas de plantillas ya existentes.

Pero se potencia y se impone junto con el enfoque de ciclo de vida del componente (**component lifecycle**), que permite manejar en forma muy clara la *continuación* de rendering que se originó en el servidor y ha de seguir en el browser. Por ejemplo:

> You can start with a static representation of data, subscribe to realtime updates from a server, and change it over time, for example. Or perhaps it just remains static.

#### Cero setup. Usar el sistema de archivos como un API

Generalmente, la arquitectura de un proyecto de aplicación web comienza con la creación de un archivo `package.json` en una carpeta nueva, que sirve por ejemplo para centralizar scripts de compilación y ejecución en modo de prueba, como manifiesto de las dependencias, etcétera. Al ejecutar `npm install` las dependencias se instalan en la carpeta `node_modules`.

> Next.js extends that structure by introducing a `pages` sub-directory where your top-level components live.

El archivo `pages/index.js` (que mapea a `/`) puede invocar toda una jerarquía de componentes, y por otro lado si hay otro archivo `pages/about.js` (que automáticamente se mapea a `/about`) se establece también como la cabeza de un mini-app propiamente dicho.

#### Solo Javascript. Todo es una función

Cada ruta (archivo *.js) es un módulo ES6 que exporta una `function` o `class` que extiende `React.Component`.

Cada componente del nivel más alto (index, about...) puede importar uno o más componentes (normalmente de una sub-carpeta `componentes`.

Cualquier componente puede introducir cambios en el `<head>` de una página.

También se alienta "CSS en JS". Por defecto por la librería [glamor](https://github.com/threepointone/glamor), pero hay muchas otras opciones y cada día se agregan más a la carpeta `examples` en el [repo](https://github.com/zeit/next.js).

> We think this model offers superior performance, composability and integration with the server-rendering pipeline. We cover this decision with more depth in the FAQ.

#### Rendering del lado del servidor y entrega de código en paquetes de código partidas automáticos

* Se efectúa el rendering de cada componente dentro de la carpeta `pages/` en el lado del servidor.
* Si un componente tiene muchos `import`, esto no afecta el performance de otras páginas

Adicionalmente, se compilan todos los `<Link>` (o uso del `next/router`) la página invocada es incluido también.

#### *fetching* de los datos se implementa según el criterio del desarrollador

Next.js makes a very important extension to the React's Component contract: `getInitialProps`. Ejemplo:

```
import React from 'react'
import 'isomorphic-fetch'
export default class extends React.Component {
  static async getInitialProps () {
    const res = await fetch('https://api.company.com/user/123')
    const data = await res.json()
    return { username: data.profile.username }
  }
}
```

> As you can see, the contract is very simple and unopinionated: getInitialProps must return a Promise that resolves to a `JavaScript` object, which then populates the component's props.

Se puede usar APIs REST, GraphQL, Redux, etc.

#### La anticipación es la clave del performance

Entonces no estamos ni en una aplicación web cuyo rendering se completa totalmente en el lado del servidor, ni en el otro extremo del **single page app (SPA)** (app de una sola página con ningún rendering en el lado del servidor), sino en una síntesis más avanzado capaz de dar respuesta inmediata al usuario pero que conserva todas las ventajas del SPA.

Y el `fetching` de los datos puede ser repartido dinámicamente entre el servidor y la aplicación cliente.

#### Desplegamiento (deployment) sencillo

Se puede desplegar apps en el hosting `now` desde la misma línea de comando que se usa para el desarrollo, con un script apropriado en `package.json`. 

Pero no es obligatorio usar los servicios de `now`, se puede desplegar con cualquier otro método que se usa habitualmente con Node.js.

#### Otros proyectos interesantes cuyas características [se van incorporando](https://github.com/zeit/next.js/wiki/Roadmap#nextjs-200) a Next.js

* [Vue.js](https://github.com/vuejs/vue-hackernews-2.0)
* [Gatsby](https://github.com/gatsbyjs/gatsby)
* [Ember+Fastboot](https://ember-fastboot.com/)
* tu favorito?




