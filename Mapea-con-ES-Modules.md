A día de hoy, es muy común realizar los desarrollos en base a "módulos", importando aquellos que necesitamos de una librería o código determinado. Mapea, en su código, sigue este principio, pero a la hora de distribuirlo se ha optado como primera opción una única librería minificada sin exponer dichos módulos. Esto es así para poder asegurar la retrocompatibilidad con versiones, una de las máximas de Mapea, lo que no impide que se esté ya estudiando su publicación como paquete NPM en el NPM Registry.

De todas formas, si se está acometiendo un desarrollo con ES Modules y se necesita importar Mapea a modo de módulo, puede hacerse importando la librería de forma completa. Para ello, es necesario realizar un _import_ del minificado y su configuración. De esta forma tendremos disponible en la variable _M_ (o _window.M_ al ser global) toda la funcionalidad de Mapea

```javascript
import './lib/mapea/mapea-core/mapea-5.1.0.ol.min'
import './lib/mapea/mapea-core/configuration-5.1.0'

//En M o window.M tendremos toda la funcionalidad de Mapea
let map = M.map({
   container:"map"
})
```