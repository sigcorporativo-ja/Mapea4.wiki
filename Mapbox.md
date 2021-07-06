> :warning: **Mapbox descontinuó su soporte para capas Studio Classic styles en el 2020, por lo que esta funcionalidad está deprecada y se desaconseja su uso**

Si el usuario dispone de un access token para visualizar capas [Mapbox](https://www.mapbox.com/), puede construirlas en Mapea de la siguiente manera:  

``` javascript
var mapajs = M.map({
  container: "map",
  layers: [new M.layer.Mapbox({
    url: "https://api.mapbox.com/v4/",
    name: "mapbox.satellite",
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
* **accessToken**: token de acceso mapbox. **El token de acceso que Mapea usa por defecto sirve a efectos de desarrollo y pruebas, por lo que su uso no es apto para sistemas en producción, donde deberá usarse un token propio.**
* **legend**:  _Opcional_ - Nombre a mostrar en el TOC.
* **transparent**: _Opcional_ - Si es capa base o no.

[Ejemplo funcional](https://jsfiddle.net/sigcJunta/bn2koduc/)