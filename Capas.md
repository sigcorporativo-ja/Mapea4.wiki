Las **capas** son para Mapea los proveedores de información espacial que mostrar en el mapa. Existen diversos formatos bajo los que ofrecer esas capas, y estos son los que acepta Mapea:
  
[WMS](https://github.com/sigcorporativo-ja/Mapea4/wiki/WMS), [WFS](https://github.com/sigcorporativo-ja/Mapea4/wiki/WFS)  , [WMC](https://github.com/sigcorporativo-ja/Mapea4/wiki/WMC), [WMTS](https://github.com/sigcorporativo-ja/Mapea4/wiki/WMTS), [KML](https://github.com/sigcorporativo-ja/Mapea4/wiki/KML), [GeoJSON](https://github.com/sigcorporativo-ja/Mapea4/wiki/GeoJSON), [Mapbox](https://github.com/sigcorporativo-ja/Mapea4/wiki/Mapbox)  

Existen varios métodos que permiten gestionar las capas de un mapa.  

``` javascript
// Acceder y eliminar las capas del mapa
var capas = mapajs.getLayers();
mapajs.removeLayers(layer1); // eliminar una o varias capas

// Capas específicas por tipo/filtro: WMS, WFS, WMC, KML, WMTS
var layersWMS = mapajs.getWMS({name:'batimetría'}); // capas WMS que cumplen el filtro
var layersWFS = mapajs.getWFS(); // todas las capas WFS

// Buscar las capas base, si hay alguna
var capasBase = mapajs.getBaseLayers(); // capas WMS o WMTS que sean base
```  
> :bulb: <a> Las capas [WMC](https://github.com/sigcorporativo-ja/Mapea4/wiki/WMC) son especiales, ya que definen y generan a su vez otras capas que se añaden al mapa. </a>  
 