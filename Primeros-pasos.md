Para añadir un mapa básico a tu página web, realiza los siguientes pasos:

1.- Importa los siguientes ficheros en tu html:

`<!-- fichero estilos -->`  
`http://mapea4-sigc.juntadeandalucia.es/assets/css/mapea.ol3.min.css`

`<!-- ficheros javascript -->`  
`http://mapea4-sigc.juntadeandalucia.es/js/mapea.ol3.min.js`  
`http://mapea4-sigc.juntadeandalucia.es/js/configuration.js`

2.- Añade un elemento _div_ donde quieras que se muestre el mapa, asignándole un _id_:  
`<div id="map" class="container"></div>`

3.- Crea el mapa mediante la siguiente instrucción javascript, especificando el _id_ del _div_ que hemos creado:  
`mapajs = M.map({`  
&nbsp;&nbsp;`container:"map"`  
`});`  

Como no hemos especificado qué datos o capas queremos ver, por defecto Mapea muestra el **Callejero Digital de Andalucía Unificado**, consulta otras secciones de esta wiki para ver cómo cambiarlo y mostrar la información geográfica que quieras. El resultado podemos verlo en el siguiente código funcional:  [Mapea4 básico](http://jsfiddle.net/sigcJunta/t8d0safo/)  

Además de programarlo directamente, otra opción alternativa a este paso 3 sería llamar al API Rest, que generará el código javascript del visor por nosotros. Para este ejemplo básico, únicamente necesitaría conocer el _id_ del _div_ donde dibujar el mapa:  
`<script type="text/javascript" src="http://mapea4-sigc.juntadeandalucia.es/api/js?container=map"></script>`
