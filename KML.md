**KML** (**K**eyhole **M**arkup **L**anguage)

Las capas KML pueden ser estáticas o dinámicas
* **estática**: fichero servido a través de un servidor de aplicaciones (p.ej. http://mapea4-sigc.juntadeandalucia.es/files/kml/museos_utf.kml)
* **dinámica**: servicio que genera el KML al vuelo (p.ej. http://mapea-sigc.juntadeandalucia.es/sepim_server/api/datos/kml/1273/item/329) 

Hay varias formas de añadir capas KML en Mapea:

1.- En el constructor del mapa:
``` javascript 
mapajs = M.map({
	      container:"map",
          layers: ["KML*capaKML*http://mapea-sigc.juntadeandalucia.es/sepim_server/api/datos/kml/1273/item/329*true"]
	     });
```
2.- Mediante los métodos addKML/addLayers:
``` javascript
//modo objeto 
mapajs.addKML(new M.layer.KML({
                url: "http://mapea-sigc.juntadeandalucia.es/sepim_server/api/datos/kml/1273/item/329",
                name: "capaKML",
                extract: true
              }));
//modo cadena
mapajs.addKML("KML*capaKML*http://mapea-sigc.juntadeandalucia.es/sepim_server/api/datos/kml/1273/item/329*true");
```
Los parametros indicados corresponden a:
* **url**: url del fichero o servicio
* **name**: nombre de la capa que aparecerá en la leyenda
* **extract**: indica si debe mostrar el popup de información al pinchar sobre un elemento

Se puede ver un ejemplo funcional en [jsFiddle - Mapea4 KML](http://jsfiddle.net/sigcJunta/nj4kspjd/)

Los métodos de mapa _getKML(layer)_ y _removeKML(layer)_ permiten gestionar las capas KML existentes.

doc API: [M.layer.KML](http://mapea4-sigc.juntadeandalucia.es/doc/M.layer.KML.html)