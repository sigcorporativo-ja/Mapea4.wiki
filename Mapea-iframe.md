Al igual que se hacía con Mapea3, Mapea4 puede ser integrado en paǵinas web mediante el uso de iframes.
A través del API REST se puede incluir un visualizador interactivo en cualquier página web sin necesidad de disponer de conocimientos específicos en programación ni en el ámbito de los SIG. Para ello únicamente es necesario que el usuario configure el mapa a visualizar a través de una URL:

http://mapea4-sigc.juntadeandalucia.es/?wmcfile=callejero,cdau_satelite&controls=mouse,layerswitcher,overviewmap,scaleline,location&layers=WMS*Redes*http://www.ideandalucia.es/wms/mta400v_2008?*Redes_energeticas*true&getfeatureinfo=html

Esto puede integrarse directamente en un iframe, como se hacía anteriormente:

```html
<iframe height="350px" width="500px" src="http://mapea4-sigc.juntadeandalucia.es/?wmcfile=callejero,cdau_satelite&controls=mouse,layerswitcher,overviewmap,scaleline,location&layers=WMS*Redes*http://www.ideandalucia.es/wms/mta400v_2008?*Redes_energeticas*true&getfeatureinfo=html"></iframe>
```
> :bulb: <a> En la mayoría de los mapas, puede utilizarse cualquier tamaño de iframe, pero para la correcta visualización y funcionamiento del mismo cuando hay bastantes controles, el tamaño mínimo de este iframe debe de ser width="600" height="400" </a>

Por tanto, mediante parámetros en la url, podremos configurar un mapa incrustable mediante un iframe. Los parámetros posibles a configurar son: 

<table>
        <tbody>
          <tr>
            <th scope="col"><b>Parámetro</b></th>
            <th colspan="2" scope="col"><b>Descripción</b></th>
          </tr>
          <tr>
            <td rowspan="3"><b>wmcfile</b></td>
            <td colspan="2">indica el/los ficheros WMC a cargar</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>url</u>: url del WMC<br>- <u>nombre</u>: nombre que aparecerá en el selector<br>ó<br>-
 <u>nombrePredefinido</u>: nombre de uno de los contextos predefinidos disponibles</td>
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?wmcfile=http://www.callejerodeandalucia.es/wmc/context_cdau_callejero.xml*mapa,cdau_satelite'>http://mapea4-sigc.juntadeandalucia.es/?wmcfile=http://www.callejerodeandalucia.es/wmc/context_cdau_callejero.xml*mapa,cdau_satelite</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>layers</b></td>
            <td colspan="2">indica el/las capas a cargar</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>tipoCapa</u>: tipo capa OGC<br>- <u>nombreLeyenda</u>: nombre que aparecerá en la leyenda<br>- 
 <u>urlServicio</u>: url al servicio OGC<br>- 
 <u>nombreCapa</u>: nombre de la capa OGC<br>- 
 <u>transparent</u>: 'false' si es una capa base, 'true' en caso contrario<br>- 
 <u>tiled</u>: 'true' si queremos dividir la capa en tiles, 'false' en caso contrario </td>
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?layers=WMS*Municipios*http://www.ideandalucia.es/wms/dea100_divisiones_administrativas?*terminos_municipales*false*true'>http://mapea4-sigc.juntadeandalucia.es/?layers=WMS*Municipios*http://www.ideandalucia.es/wms/dea100_divisiones_administrativas?*terminos_municipales*false*true</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>zoom</b></td>
            <td colspan="2">nivel de zoom aplicado</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>nivelZoom</u>: número entero que indica el nivel de zoom a aplicar
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?zoom=6'>http://mapea4-sigc.juntadeandalucia.es/?zoom=6</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>center</b></td>
            <td colspan="2">coordenadas de centrado del mapa. </td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>coordX</u>: coordenada X<br>- <u>coordY</u>: coordY<br>-
 <u>dibujar chincheta</u>: 'false' para solo centrar y 'true' para dibujar una chincheta</td>
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?center=235061.9,4141933.04*true&zoom=6'>http://mapea4-sigc.juntadeandalucia.es/?center=235061.9,4141933.04*true&zoom=6</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>label</b></td>
            <td colspan="2">cadena de texto que será visualizada como texto html en un popup en el centro del mapa o en las coordenadas indicadas mediante center</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>texto</u>: texto a mostrar. soporta código html
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?label=texto con <b>html</b>'>http://mapea4-sigc.juntadeandalucia.es/?label=texto con \<b>html\</b></a></td>
          </tr>
<tr>
            <td rowspan="3"><b>bbox</b></td>
            <td colspan="2">encuadre de visualización del mapa</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>minX</u>: coordenada menor eje X<br>- <u>minY</u>: coordenada menor eje Y<br>- <u>maxX</u>: coordenada mayor eje X<br>- <u>maxY</u>: coordenada mayor eje Y
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?bbox=323020.1,4126873.2,374759.9,4152013.3'>http://mapea4-sigc.juntadeandalucia.es/?bbox=323020.1,4126873.2,374759.9,4152013.3</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>maxextent</b></td>
            <td colspan="2">máxima extensión permitida; a diferencia del bbox, no se dibujará el mapa fuera de los límites establecidos</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>minX</u>: coordenada menor eje X<br>- <u>minY</u>: coordenada menor eje Y<br>- <u>maxX</u>: coordenada mayor eje X<br>- <u>maxY</u>: coordenada mayor eje Y
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?maxextent=323020.1,4126873.2,374759.9,4152013.3'>http://mapea4-sigc.juntadeandalucia.es/?maxextent=323020.1,4126873.2,374759.9,4152013.3</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>controls</b></td>
            <td colspan="2">controles a incluir en el mapa</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>Pueden incluiser los siguientes controles, separados por coma:<br>
- <u>scale</u>: escala del mapa<br>
- <u>scaleLine</u>: línea de escala<br>
- <u>panzoom</u>: control de zoom<br>
- <u>panzoombar</u>: control de zoom con barra de nivel<br>
- <u>layerswitcher</u>: control de gestión de capas<br>
- <u>mouse</u>: coordenadas del ratón<br>
- <u>overviewmap</u>: mapa miniatura<br>
- <u>location</u>: representa la posición del usuario<br>
  :bulb: Más información en <a href='https://github.com/sigcorporativo-ja/Mapea4/wiki/Controles-b%C3%A1sicos'>Controles básicos</a>
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?controls=layerswitcher,overviewmap,mouse,panzoombar'>ttp://mapea4-sigc.juntadeandalucia.es/?controls=layerswitcher,overviewmap,mouse,panzoombar</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>getfeatureinfo</b></td>
            <td colspan="2">añade la herramienta de consulta</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>Soporta tres formatos, teniendo en cuenta que el servidor debe soportar el indicado:<br>
- <u>plain</u>: texto plano (por defecto si no se indica ninguno)<br>
- <u>gml</u>: respuesta en formato GML<br>
- <u>html</u>: respuesta en HTML<br>
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?controls=navtoolbar&layers=WMS*Capa2*http://www.ideandalucia.es/wms/mta400r_2008?*MTA400*false,WMS*Capa1*http://www.juntadeandalucia.es/medioambiente/mapwms/REDIAM_GeoParques?*GeoParques*true&getfeatureinfo=html'>http://mapea4-sigc.juntadeandalucia.es/?controls=navtoolbar&layers=WMS*Capa2*http://www.ideandalucia.es/wms/mta400r_2008?*MTA400*false,WMS*Capa1*http://www.juntadeandalucia.es/medioambiente/mapwms/REDIAM_GeoParques?*GeoParques*true&getfeatureinfo=html</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>projection</b></td>
            <td colspan="2">permite configurar el sistema de referencia en el cual se visualiza el mapa. </td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>EPSG</u>: código EPSG a utilizar<br>
- <u>unidades</u>: 'm' para metros y 'd' para grados
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?layers=WMS*Capa%20wms*http://www.ideandalucia.es/wms/mta400r_2008?*MTA400*false&projection=EPSG:4326*d'>http://mapea4-sigc.juntadeandalucia.es/?layers=WMS*Capa%20wms*http://www.ideandalucia.es/wms/mta400r_2008?*MTA400*false&projection=EPSG:4326*d</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>geosearch</b></td>
            <td colspan="2">buscador de elementos espaciales a través de un servicio de Geobúsquedas. </td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>urlGB</u>: url del servicio de geobúsquedas<br>
- <u>core</u>: core del servicio sobre el que realizar las consultas<br>
- <u>manejador</u>: manejador del core indicado<br>
  :bulb: Si no se indica un servicio/core distinto, se usará el de por defecto del SIGC
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?geosearch=http://geobusquedas-sigc.juntadeandalucia.es/*sigc*/search'>http://mapea4-sigc.juntadeandalucia.es/?geosearch=http://geobusquedas-sigc.juntadeandalucia.es/*sigc*/search</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>geosearchbylocation</b></td>
            <td colspan="2">buscador de elementos espaciales cercano a la posición del usuario</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>urlCompleta</u>: url del servicio de geobúsquedas, incluido core y manejador<br>
- <u>distancia</u>: radio de búsqueda en metros<br>
:bulb: Si no se indica alguno de los parámetros, se tomarán los de por defecto
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?geosearchbylocation=500'>http://mapea4-sigc.juntadeandalucia.es/?geosearchbylocation=500</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>searchstreet</b></td>
            <td colspan="2">control para búsqueda de direcciones</td>
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?searchstreet'>http://mapea4-sigc.juntadeandalucia.es/?searchstreet</a></td>
          </tr>
<tr>
            <td rowspan="3"><b>locality</b></td>
            <td colspan="2">especifica el municipio sobre el cuál se realizarán las búsquedas de la operación searchstreet</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td>- <u>codigoINE</u>: código INE para limitar las búsquedas
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> <a href='http://mapea4-sigc.juntadeandalucia.es/?searchstreet&locality='>http://mapea4-sigc.juntadeandalucia.es/?searchstreet</a></td>
          </tr>
        </tbody>
      </table>

Cabe destacar que el uso de iframes conlleva limitaciones en el acceso al DOM del mismo, así como de políticas de origen. 
