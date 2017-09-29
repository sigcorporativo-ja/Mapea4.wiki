Cuando se presenta un problema o la aplicación no funciona como debiera, lo primero que debe hacer el desarrollador es activar las herramientas de depuración de las que disponga el navegador que esté usando, tales como las [Chrome DevTools](https://developers.google.com/web/tools/chrome-devtools/), o el complemento [Firebug](http://getfirebug.com/) para Firefox. Con dichas herramientas se pueden visualizar mensajes de error, advertencias, peticiones de red, y muchas más información que ayudará a diagnosticar la causa del problema.

Presentamos a continuación una lista con algunos de estos problemas que puede encontrar el desarrollador, junto a las posibles soluciones:

- Problema: El mapa se queda en blanco. La consola de error muestra el mensaje '_Promise is not defined_ '.  
  Solución: El navegador  [no es compatible](https://kangax.github.io/compat-table/es6/) con la versión de javascript [ES2015](https://en.wikipedia.org/wiki/ECMAScript), se necesita importar la librería:  

  ```javascript
   <script type="text/javascript" src="https://mapea4-sigc.juntadeandalucia.es/vendor/browser-polyfill.js"></script>
  ```

- Problema: al usar mapea junto con JQuery Mobile, se cambian los estilos de algunos controles.  
  Solución: modificar la plantilla html del control y añadirle la etiqueta _data-role="none"_, quedando así:
```html
   <select class="m-wmcselector-select" data-role="none">
```