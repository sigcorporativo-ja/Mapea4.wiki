A diferencia de las capas raster, donde el cliente recibe una imagen de la misma generada por el servidor de mapas, las capas vectoriales se descargan al cliente, y éste es el que las representa. Mapea soporta los siguientes tipos de capas vectoriales:  

[WFS](https://github.com/sigcorporativo-ja/Mapea4/wiki/WFS), [GeoJSON](https://github.com/sigcorporativo-ja/Mapea4/wiki/GeoJSON), [KML](https://github.com/sigcorporativo-ja/Mapea4/wiki/KML)  

El cliente dispone de los elementos geográficos o **features** que forman la capa, y de cada uno de ellos posee a su vez todos sus atributos, tanto su geometría como los campos alfanuméricos.  

Algunos métodos comunes a todas las capas vectoriales:  
``` javascript
// Array con los elementos de la capa
var elementos = capaVectorial.getFeatures();
// Obtener la extension de los features
var bbox = capaVectorial.getFeaturesExtent();
// Eliminar features concretos
capaVectorial.removeFeatures([feat1,feat2]);
// O eliminarlos todos
capaVectorial.clear();

```
Ejemplo funcional en Jsfiddle.  

En las secciones de [features](https://github.com/sigcorporativo-ja/Mapea4/wiki/features) y [filtros](https://github.com/sigcorporativo-ja/Mapea4/wiki/features) puede obtener más información relativa a este tipo de capas.