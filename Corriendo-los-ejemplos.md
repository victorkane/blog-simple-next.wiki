### Clonando el repo y colocando los ejemplos en su propia carpeta sin git

Clonar el repo de `next.js`, extricar la carpeta `examples` a su propio lugar, luego borrar lo que queda de la carpeta next.

```
git clone https://github.com/zeit/next.js.git
mv next.js/examples next-examples
rm -rf next.js
```

Ahora tenemos una carpeta de ejemplos. Para instalar las dependencias y correr, por ejemplo, `with-redux`, hacemos:

```
cd next-examples/with-redex
npm install
npm run dev
```

### Referencias

* [react-redux API for Provider and connect()](https://github.com/reactjs/react-redux/blob/master/docs/api.md)
* [Documentación sobre el uso de Redux con React](http://redux.js.org/docs/basics/UsageWithReact.html)