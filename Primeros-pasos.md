Para añadir un mapa básico a tu página web, realiza los siguientes pasos:

1.- Importa los siguientes ficheros en tu html:
```html
<!-- fichero estilos -->
<link href="http://mapea4-sigc.juntadeandalucia.es/assets/css/mapea.ol.min.css" rel="stylesheet" />

<!-- ficheros javascript -->
<script type="text/javascript" src="http://mapea4-sigc.juntadeandalucia.es/js/mapea.ol.min.js"></script>
<script type="text/javascript" src="http://mapea4-sigc.juntadeandalucia.es/js/configuration.js"></script>
```

2.- Añade un elemento _div_ donde quieras que se muestre el mapa, asignándole un _id_:
```html
<div id="map"></div>
```

3.- Crea el mapa mediante la siguiente instrucción javascript, especificando el _id_ del _div_ que hemos creado:  
```javascript 
mapajs = M.map({
   container:"map"
});
```
Como no hemos especificado qué datos o capas queremos ver, por defecto Mapea muestra el **Callejero Digital de Andalucía Unificado**, consulta otras secciones de esta wiki para ver cómo cambiarlo y mostrar la información geográfica que quieras. El resultado podemos verlo en el siguiente código funcional:  [Mapea4 básico](http://jsfiddle.net/sigcJunta/t8d0safo/)  

**JSONP**

Además de programarlo directamente, otra alternativa al paso 3 sería llamar al API Rest, que generará el código javascript del visor por nosotros. Para este ejemplo básico, únicamente necesitaría conocer el _id_ del _div_ donde dibujar el mapa:
```html  
<script type="text/javascript" src="http://mapea4-sigc.juntadeandalucia.es/api/js?container=map"></script>
```
Y en caso de que queramos manipular el objeto mapa después de que nos sea devuelto, podemos indicar como parámetro opcional una función de **callback**:  
```javascript  
<script src="http://mapea4-sigc.juntadeandalucia.es/api/js?container=map&callback=mifuncion">
</script>
function mifuncion(json) {
  var mapajs = json;
  mapajs.addControls(['scale', 'location', 'layerswitcher']);
}
```
[JSFiddle](http://jsfiddle.net/sigcJunta/hzrmo3pf/)  

**Versionado de Mapea**  
Existe la posibilidad de fijar una versión x.y.z específica de Mapea, añadiendo la versión al nombre del recurso. Por ejemplo, para usar la versión 4.0.3:  
```javascript 
<!-- fichero estilos -->
<link href="http://mapea4-sigc.juntadeandalucia.es/assets/css/mapea-4.0.3.ol.min.css" rel="stylesheet" />

<!-- ficheros javascript -->
<script type="text/javascript" src="http://mapea4-sigc.juntadeandalucia.es/js/mapea-4.0.3.ol.min.js"></script>
<script type="text/javascript" src="http://mapea4-sigc.juntadeandalucia.es/js/configuration.js"></script>
```
