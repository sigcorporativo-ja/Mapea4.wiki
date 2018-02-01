Al igual que se hacía con Mapea3, Mapea4 puede ser integrado en paǵinas web mediante el uso de iframes.
A través del API REST se puede incluir un visualizador interactivo en cualquier página web sin necesidad de disponer de conocimientos específicos en programación ni en el ámbito de los SIG. Para ello únicamente es necesario que el usuario configure el mapa a visualizar a través de una URL:

http://mapea4-sigc.juntadeandalucia.es/?wmcfile=callejero,cdau_satelite&controls=mouse,panzoombar,panzoom,navtoolbar,layerswitcher,overviewmap,scale,scaleline,location&layers=WMS*Redes*http://www.ideandalucia.es/wms/mta400v_2008?*Redes_energeticas*true,WMTS*http://www.ideandalucia.es/geowebcache/service/wmts?*toporaster&getfeatureinfo=html

Esto puede integrarse directamente en un iframe, como se hacía anteriormente:

```html
<iframe height="350px" width="500px" src="http://mapea4-sigc.juntadeandalucia.es/?wmcfile=callejero,cdau_satelite&controls=mouse,panzoombar,panzoom,navtoolbar,layerswitcher,overviewmap,scale,scaleline,location&layers=WMS*Redes*http://www.ideandalucia.es/wms/mta400v_2008?*Redes_energeticas*true,WMTS*http://www.ideandalucia.es/geowebcache/service/wmts?*toporaster&getfeatureinfo=html"></iframe>
```
Parámetro | Descripción
---|---
action |
operations |
wmcfile |
layers |
center |
bbox |
zoom |
maxextent |
controls |
getfeatureinfo |
projection |
label |
locality |
geosearch |
geosearchbylocation |

:bulb: Para la correcta visualización y funcionamiento del mashup incrustado en el iframe el tamaño mínimo de este iframe debe de ser width="600" height="400" 

Cabe destacar que el uso de iframes conlleva limitaciones en el acceso al DOM del mismo, así como de políticas de origen. 


