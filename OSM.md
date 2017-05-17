Puede visualizarse la capa de [Open Street Map](https://www.openstreetmap.org) creando el tipo de layer correspondiente:  
``` javascript
var mapajs = M.map({
  container: "map",
  layers: [new M.layer.OSM()],
  bbox: [96388, 3959795, 621889, 4299792],
  controls: ["layerswitcher", "mouse"],
  zoom: 3
});
```  
[Ejemplo funcional](http://jsfiddle.net/sigcJunta/v2co0dzy/)



