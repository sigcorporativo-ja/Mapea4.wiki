**WFS** (**W**eb **F**eature **S**ervice) es un [estándar OGC](http://www.opengeospatial.org/standards/wfs) para la transferencia de información geográfica, donde los elementos geográficos o _features_ se transmiten en su totalidad al cliente.

Para visualizar capas WFS en Mapea, se pueden:

1.- Añadir en el constructor del mapa, tanto en modo cadena como objeto:  
``` javascript
// Ejemplo de caps WFS en modo cadena 
var mapajs = M.map({
  container: "map",
  controls: ["layerswitcher"],
  wmcfiles: ["cdau"],
  layers: ["WFST*Campamentos*http://geostematicos-sigc.juntadeandalucia.es/geoserver/sepim/ows?*sepim:campamentos*MPOINT"]
});
```
2.- O añadiéndolas con el método correspondiente:
``` javascript
var layer = new M.layer.WFS({
  url: "http://geostematicos-sigc.juntadeandalucia.es/geoserver/tematicos/ows?",
  namespace: "tematicos",
  name: "Provincias",
  legend: "Provincias",
  ids:"3,4"
});

mapajs.addWFS(layer);
```
Donde:
* **url**: url del servicio WFS.   
* **namespace**: workspace asociado a la capa.   
* **name**: nombre de la capa en el servidor.  
* **legend**: indica el nombre que queremos que aparezca en el árbol de contenidos, si lo hay.  
* **ids**: _Opcional_ - identificadores por los que queremos filtrar los features.  

[Ejemplo funcional en JSFiddle](http://jsfiddle.net/sigcJunta/7uabpz1z/)  

> <img src="http://www.juntadeandalucia.es/servicios/madeja/sites/all/themes/madeja/images/main-message-img.png" width="8" height="12"><a> Una capa WFS puede ser editada si el servidor tiene habilitadas las operaciones transaccionales sobre la misma. Consulta el plugin de **edición WFST** de Mapea para saber más. </a>

Doc API: [M.Layer.WFS](http://mapea4-sigc.juntadeandalucia.es/doc/M.layer.WFS.html)
