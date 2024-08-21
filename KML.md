**KML** (**K**eyhole **M**arkup **L**anguage)

Las capas KML pueden ser estáticas o dinámicas
* **estática**: fichero servido a través de un servidor de aplicaciones (p.ej. https://mapea4-sigc.juntadeandalucia.es/files/kml/museos_utf.kml)
* **dinámica**: servicio que genera el KML al vuelo (p.ej. https://mapea-sigc.juntadeandalucia.es/sepim_server/api/datos/kml/1193/item/341) 

Hay varias formas de añadir capas KML en Mapea:

1.- En el constructor del mapa:
``` javascript 
mapajs = M.map({
	      container:"map",
          layers: ["KML*capaKML*https://mapea-sigc.juntadeandalucia.es/sepim_server/api/datos/kml/1273/item/329*true"]
	     });
```
2.- Mediante los métodos addKML/addLayers:
``` javascript
//modo objeto 
mapajs.addKML(new M.layer.KML({
                url: "https://mapea-sigc.juntadeandalucia.es/sepim_server/api/datos/kml/1273/item/329",
                name: "capaKML",
                extract: true
              }));
//modo cadena
mapajs.addKML("KML*capaKML*http://mapea-sigc.juntadeandalucia.es/sepim_server/api/datos/kml/1273/item/329*true");
```
Los parametros indicados corresponden a:
* **url**: url del fichero o servicio.
* **name**: nombre de la capa que aparecerá en la leyenda. Debe ser único.
* **extract**: _opcional_ - (true|false) indica si debe mostrar el popup de información al pinchar sobre un elemento.
* **label**: (v5.1+) _opcional_ - (true|false) activar o no etiquetado.

Se puede ver un ejemplo funcional en [jsFiddle - Mapea4 KML](https://jsfiddle.net/sigcJunta/nj4kspjd/)

Los métodos de mapa _getKML(layer)_ y _removeKML(layer)_ permiten gestionar las capas KML existentes.  

**Simbologia**  

Algunas indicaciones respecto a la simbología de los KML:  
* Si la capa es puntual y dispone de simbología que usa imágenes externas, en el mapa se mostrarán las imágenes con su tamaño real. Puede reducirse o ampliarse definiendo un 'scale' en su estilo asociado.  
* Si las imágenes externas de los iconos no están alojadas en servidores que permitan CORS, pueden dar problemas y no dibujarse. En ese caso, es mejor definir la imagen con su base64 dentro del KML en vez de por su url. Por ejemplo:  
```XML
<!-- En vez de usar su url -->
<Style id="Style1">
  <IconStyle>
     <Icon>
       <href>https://www.dominio.com/icono.png</href>
     </Icon>
  </IconStyle>
...
</Style>
<!-- Usamos su base64 -->
<Style id="Style1">
  <IconStyle>
     <Icon>
       <href>data:image/png;base64,iVBOR...</href>
     </Icon>
  </IconStyle>
...
</Style>
```

* Cada elemento de la capa KML se etiqueta por defecto con el valor de su atributo 'name'. Se puede modificar el estilo del etiquetado mediante un 'LabelStyle'. Para eliminarlo por completo, basta con especificar un scale 0.  

```XML
<Style id="estilo1">
 <IconStyle>
  <scale>0.5</scale>
  <Icon>
    <href>url_imagen.png</href>
  </Icon>
 </IconStyle>
 <LabelStyle>
   <scale>0</scale>
 </LabelStyle>
</Style>
```
Ejemplo de estilo que reduce a la mitad el tamaño del icono, y elimina el etiquetado.  

doc API: [M.layer.KML](https://mapea4-sigc.juntadeandalucia.es/mapea/doc/module-M_layer_KML-KML.html)