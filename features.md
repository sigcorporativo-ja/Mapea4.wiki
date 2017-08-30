Un **feature** representa un fenómeno o elemento geográfico de una capa vectorial. Está formado por un _identificador_, una _geometría_ y una serie de atributos alfanuméricos o _propiedades_. Cuando un servidor de mapas nos devuelve una capa vectorial, nos está mandando el conjunto de todos los features o elementos que la forman:  

``` javascript
var mapajs = M.map({
  container: "map",
  wmcfiles: ["cdau"]
});

//capa vectorial GeoJSON de provincias servida  
let layer = new M.layer.GeoJSON({
  name: "Provincias",
  url: "http://geostematicos-sigc.juntadeandalucia.es/geoserver/tematicos/ows?service=WFS&version=1.0.0&request=GetFeature&typeName=tematicos:Provincias&maxFeatures=50&outputFormat=application/json"
});

mapajs.addLayers(layer);

// Cada feature es una provincia en esta capa
layer.on(M.evt.LOAD, function() {
  layer.getFeatures().forEach(function(feature) {
    console.log('Provincia: ' + feature.getAttribute('nombre'));
  })
});
```  
Dispone de métodos para obtener/establecer su id, sus atributos y su geometría, como puede verse en este [Jsfiddle](http://jsfiddle.net/fbma/5rm0unks/)  





