Las **capas** son para Mapea la información espacial que mostrar en el mapa. Son de tipo **raster** cuando consisten en imágenes, formadas a su vez por un conjunto de pixeles, creadas generalmente por servidores de mapas externos al cliente en función de los parámetros que indiquemos. El cliente, por tanto, recibe una _representación_ de los datos geográficos, no los datos en sí. 

Mapea soporta los siguientes tipos de capas raster:
  
[WMS](https://github.com/sigcorporativo-ja/Mapea4/wiki/WMS), [WMTS](https://github.com/sigcorporativo-ja/Mapea4/wiki/WMTS), [WMC](https://github.com/sigcorporativo-ja/Mapea4/wiki/WMC), [Mapbox](https://github.com/sigcorporativo-ja/Mapea4/wiki/Mapbox), [OSM](https://github.com/sigcorporativo-ja/Mapea4/wiki/OSM)    

Existen varios métodos que permiten gestionar las capas de un mapa.  

``` javascript
// Acceder y eliminar las capas del mapa
var capas = mapajs.getLayers();
mapajs.removeLayers(layer1); // eliminar una o varias capas

// Capas específicas por atributo: WMS, WFS, WMC, KML, WMTS
var layersWMS = mapajs.getWMS({name:'batimetría'}); // capas WMS que cumplen la condicion

// Buscar las capas base, si hay alguna
var capasBase = mapajs.getBaseLayers(); // capas WMS o WMTS que sean base
```  
> :bulb: <a> Las capas [WMC](https://github.com/sigcorporativo-ja/Mapea4/wiki/WMC) son especiales, ya que definen y generan a su vez otras capas que se añaden al mapa. </a>  
 