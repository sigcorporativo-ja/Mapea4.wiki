**GeoJSON**, pese a no ser un estándar OGC (está [camino de convertirse en ello](http://www.opengeospatial.org/pressroom/pressreleases/2299)), es un formato de intercambio de información geográfica muy extendido que, al igual que [WFS](https://github.com/sigcorporativo-ja/Mapea4/wiki/WFS), permite tener todos los elementos en el cliente.

Un ejemplo de GeoJSON:
```json
{
  "type": "Feature",
  "geometry": {
    "type": "Point",
    "coordinates": [125.6, 10.1]
  },
  "properties": {
    "name": "Dinagat Islands"
  }
}
```
Dependiendo la fuente del GeoJSON, para añadirlo a Mapea:
> :bulb: <a> En el caso de las capas de tipo GeoJSON, se diferencia si el mismo es servido (_url_) o si por el contrario lo tenemos en local (_source_). </a>

1.- GeoJSON local:  
``` javascript
mapajs.addLayers(new M.layer.GeoJSON({
    name: "capaJson",
    source: {
    "type": "FeatureCollection",
    "features": [{
        "properties": {
            "estado": 1,
            "vendor": {
                "mapea": {}
            },
            "sede": "/Sevilla/CHGCOR003-Oficina de la zona regable del Genil",
            "tipo": "ADSL",
            "name": "/Sevilla/CHGCOR003-Oficina de la zona regable del Genil"
        },
        "type": "Feature",
        "geometry": {
            "type": "Point",
            "coordinates": [-5.278075, 37.69374444444444]
        }
    }],
    "crs": {
        "properties": {
            "name": "EPSG:4326"
        },
        "type": "name"
    }
}));

// También es posible crear una capa vacía
var layer = new M.layer.GeoJSON({
  name: "Catastro",
  crs: "25830"
});
// Y añadirle posteriormente features
...
layer.addFeatures(f);
```
> :warning: <a> El crs del GeoJSON no tiene por qué coincidir con el del mapa, siempre que sea uno de los que ya están <a href="https://github.com/sigcorporativo-ja/Mapea4/blob/master/mapea-js/src/impl/ol/js/projections.js" target="_blank">predefinidos</a>. En ese caso, Mapea se encargará de reproyectar las coordenadas automáticamente. En el caso de no especificar crs en el GeoJSON, se entenderá que usa el establecido por defecto en el estándar: EPSG:4326 </a>

Donde:
* **name**: nombre de la capa en la leyenda.   
* **source**: el propio GeoJSON.  
* **extract**: _opcional_ Activa la consulta por click en el feature.

2.- GeoJSON servido:
``` javascript
var layer = new M.layer.GeoJSON(
            {name: "Provincias", 
             url: "http://geostematicos-sigc.juntadeandalucia.es/geoserver/tematicos/ows?service=WFS&version=1.0.0&request=GetFeature&typeName=tematicos:Provincias&maxFeatures=50&outputFormat=application/json"});

mapajs.addLayers(layer);
```
Donde:
* **name**: nombre de la capa en la leyenda.   
* **url**: url del fichero o servicio que genera el GeoJSON.   
* **extract**: _opcional_ Activa la consulta por click en el feature.

Si se desea personalizar un manejador propio para mostrar un popup o label al hacer click en alguno de los features, hay que establecer el atributo **extract** a _false_, para que no sólo se active nuestro manejador.

[Ejemplo funcional en JSFiddle](http://jsfiddle.net/sigcJunta/5f84ubdy/)  

Doc API: [M.layer.GeoJSON](http://mapea4-sigc.juntadeandalucia.es/doc/M.layer.GeoJSON.html)
