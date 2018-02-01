Al igual que se hacía con Mapea3, Mapea4 puede ser integrado en paǵinas web mediante su API REST e incluso dentro de un iframe, aunque ya no se necesario y se no se aconseje su uso.
A través del API REST se puede incluir un visualizador interactivo en cualquier página web sin necesidad de disponer de conocimientos específicos en programación ni en el ámbito de los SIG. Para ello únicamente es necesario que el usuario configure el mapa a visualizar a través de una URL.
Para ello, y apoyándonos en la documentación facilitada en la sección [Personalizar el mapa], podremos construir mapas haciendo uso únicamente de una URL:

http://mapea4-sigc.juntadeandalucia.es/?wmcfile=callejero,cdau_satelite&controls=mouse,panzoombar,panzoom,navtoolbar,layerswitcher,overviewmap,scale,scaleline,location&layers=WMS*Redes*http://www.ideandalucia.es/wms/mta400v_2008?*Redes_energeticas*true,WMTS*http://www.ideandalucia.es/geowebcache/service/wmts?*toporaster&getfeatureinfo=html

```html
<html>
<head>
   <meta charset="UTF-8">
   <title>MAPEA</title>
   <link type="text/css" rel="stylesheet" href="assets/css/mapea.ol.min.css"></link>
   <style type="text/css">
     html, body {
           margin: 0;
           padding: 0;
           height: 100%;
           overflow: hidden;
     }
     #map {
           width: 500px
     }
   </style>
</head>
<body>
   <div id="map" class="m-container"></div>
   <script type="text/javascript" src="vendor/browser-polyfill.js"></script>
   <script type="text/javascript" src="js/mapea.ol.min.js"></script>
   <script type="text/javascript" src="js/configuration.js"></script>
   
   <script type="text/javascript" src="http://mapea4-sigc.juntadeandalucia.es/api/js?container=map&wmcfile=callejero,cdau_satelite&controls=mouse,panzoombar,panzoom,navtoolbar,layerswitcher,overviewmap,scale,scaleline,location&layers=WMS*Redes*http://www.ideandalucia.es/wms/mta400v_2008?*Redes_energeticas*true,WMTS*http://www.ideandalucia.es/geowebcache/service/wmts?*toporaster&getfeatureinfo=html"></script>
</body>
</html>
```
