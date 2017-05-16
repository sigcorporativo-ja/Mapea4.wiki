Si el usuario dispone de un access token para visualizar capas [Mapbox](https://www.mapbox.com/), puede construirlas en Mapea de la siguiente manera:  

``` javascript
var mapajs = M.map({
  container: "map",
  layers: [new M.layer.Mapbox({
    url: "https://api.mapbox.com/v4/",
    name: "mapbox.streets",
    accessToken: "xxxxxx",
    legend: "Calles"
  })],
  bbox: [96388, 3959795, 621889, 4299792],
  controls: ["layerswitcher", "mouse"],
  zoom: 3
});
```  
Donde:  

* **url**: url de acceso.
* **name**: nombre de la capa que se quiere visualizar.
* **accesToken**: token de acceso mapbox.
* **legend**:  _Opcional_ - Nombre a mostrar en el TOC.
* **transparent**: _Opcional_ - Si es capa base o no.

[Ejemplo funcional](http://jsfiddle.net/sigcJunta/bn2koduc/)