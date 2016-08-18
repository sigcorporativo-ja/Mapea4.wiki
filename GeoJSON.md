**GeoJSON**, pese a no ser un estándar OGC (está [camino de convertirse en ello](http://www.opengeospatial.org/pressroom/pressreleases/2299)), es un formato de intercambio de información geográfica muy extendido que, al igual que [WFS](https://github.com/sigcorporativo-ja/Mapea4/wiki/WFS), permite tener todos los elementos en el cliente.

Un ejmplo de GeoJSON:
```json
{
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
}
```

Dependiendo la fuente del GeoJSON, para añadirlo a Mapea:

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
```
Donde:
* **name**: nombre de la capa en la leyenda.   
* **source**: el propio GeoJSON. 

2.- GeoJSON servido:
``` javascript
var layer = new M.layer.GeoJSON(
            {name: "Provincias", 
             url: "http://geostematicos-sigc.juntadeandalucia.es/geoserver/tematicos/ows?service=WFS&version=1.0.0&request=GetFeature&typeName=tematicos:Provincias&maxFeatures=50&outputFormat=application/json"}));

mapajs.addLayers(layer);
```
Donde:
* **name**: nombre de la capa en la leyenda.   
* **url**: url del fichero o servicio que genera el GeoJSON.   


[Ejemplo funcional en JSFiddle](http://jsfiddle.net/sigcJunta/5f84ubdy/)  

> <img src="http://www.juntadeandalucia.es/servicios/madeja/sites/all/themes/madeja/images/main-message-img.png" width="8" height="12"><a> En el caso de las capas de tipo GeoJSON, se diferencia si el mismo es servido (_url_) o si por el contrario lo tenemos en local (_source_). </a>

Doc API: [M.layer.GeoJSON](http://mapea4-sigc.juntadeandalucia.es/doc/M.layer.GeoJSON.html)
