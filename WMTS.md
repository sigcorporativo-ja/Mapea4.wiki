**WMTS** (**W**eb **M**ap **T**ile **S**ervice) es un [estándar OGC](http://www.opengeospatial.org/standards/wmts) para servir información geográfica en forma de tiles pregenerados a unas resoluciones específicas. Mapea permite visualizar este tipo de capas. 

1.- Añadiéndolas en el constructor del mapa  
``` javascript
  mapajs = M.map({
    container: "map",
    layers: ["WMTS*http://www.ign.es/wmts/pnoa-ma?*OI.OrthoimageCoverage*EPSG:25830*PNOA"],
    center: [363063, 4150610],
    zoom: '4',
    controls: ['layerswitcher']
  });
```

2.- Con el método correspondiente:  
``` javascript
  var layer = new M.layer.WMTS({
    url: "http://www.ideandalucia.es/geowebcache/service/wmts",
    name: "toporaster",
    matrixSet: "EPSG:25830",
    legend: "Toporaster"
  },
  {
    format: 'image/png'
  });

  mapajs.addWMTS(layer);
```
Donde:  
* **url**: Url del servicio WMTS.
* **name**: Identifier de la Layer en el Capabilities del servicio.
* **matrixSet**: La matriz seleccionada de las definidas en el Capabilities del servicio.
* **legend**: Nombre que mostrará la capa en el árbol de contenido, si existe.
* **format**: Opcionalmente, el formato en el que solicitar la imagen

[Ejemplo funcional en JSFiddle](http://jsfiddle.net/sigcJunta/L8hrootd/)

Doc API: [M.layer.WMTS](http://mapea4-sigc.juntadeandalucia.es/doc/M.layer.WMTS.html)