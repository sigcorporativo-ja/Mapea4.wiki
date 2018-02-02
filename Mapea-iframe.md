Al igual que se hacía con Mapea3, Mapea4 puede ser integrado en paǵinas web mediante el uso de iframes.
A través del API REST se puede incluir un visualizador interactivo en cualquier página web sin necesidad de disponer de conocimientos específicos en programación ni en el ámbito de los SIG. Para ello únicamente es necesario que el usuario configure el mapa a visualizar a través de una URL:

http://mapea4-sigc.juntadeandalucia.es/?wmcfile=callejero,cdau_satelite&controls=mouse,layerswitcher,overviewmap,scaleline,location&layers=WMS*Redes*http://www.ideandalucia.es/wms/mta400v_2008?*Redes_energeticas*true&getfeatureinfo=html

Esto puede integrarse directamente en un iframe, como se hacía anteriormente:

```html
<iframe height="350px" width="500px" src="http://mapea4-sigc.juntadeandalucia.es/?wmcfile=callejero,cdau_satelite&controls=mouse,layerswitcher,overviewmap,scaleline,location&layers=WMS*Redes*http://www.ideandalucia.es/wms/mta400v_2008?*Redes_energeticas*true&getfeatureinfo=html"></iframe>
```
Por tanto, mediante parámetros en la url, podremos configurar un mapa incrustable mediante un iframe. Los parámetros posibles a configurar son: 

Parámetro | Descripción
---|---
**** | . _**wmcfile**=[url\*nombre \| wmcPredefinido],..._
**layers** | indica el/las capas a cargar. _**layers**=tipoCapa\*nombreLeyenda\*urlServicio\*nombreCapa\*transparente\*tiled,..._
**center** | coordenadas de centrado del mapa. _**center**=coordX,coordY\*dibujarChincheta[true\|false]_
**bbox** | encuadre de visualización del mapa. _**bbox**=minX,minY,maxX,maxY_
**zoom** | nivel de zoom inicial del mapa. _**zoom**=nivelZoom_
**maxextent** | máxima extensión permitida; a diferencia del bbox, no se dibujará el mapa fuera de los límites establecidos
**controls** | controles a incluir. _**controls**=[scale,scaleLine,panzoom,panzoombar,layerswitcher,mouse,overviewmap,location]_. Ver  la sección [Controles básicos](https://github.com/sigcorporativo-ja/Mapea4/wiki/Controles-b%C3%A1sicos)
**getfeatureinfo** | añade la herramienta de consulta y soporta tres formatos: texto plano (por defecto), gml y html. _**getfeatureinfo**=[plain,gml,html]_
**projection** | permite configurar el sistema de referencia en el cual se visualiza el mapa. _**projection**=EPSG\*unidades[d\|m]_
**label** | cadena de texto que será visualizada como texto html en un popup en el centro del mapa o en las coordenadas indicadas mediante _center_. _**label**=texto \<b\>con html\</b\>_
**geosearch** | buscador de elementos espaciales a través de un servicio de Geobúsquedas. Si no se indica un servicio/core distinto, se usará el de por defecto del SIGC. _**geosearch**=url_geobusquedas\*core\*manejador]_
**geosearchbylocation** | buscador de elementos espaciales cercano a la posición del usuario. _**geosearchbylocation**=url_geobusquedas/core/manejador\*distancia]_
**searchstreet** | control para búsqueda de direcciones.
**locality** | especifica el municipio sobre el cuál se realizarán las búsquedas de la operación _searchstreet_. _**locality**=codigoINE_

> :bulb: <a> En la mayoría de los mapas, puede utilizarse cualquier tamaño de iframe, pero para la correcta visualización y funcionamiento del mismo cuando hay bastantes controles, el tamaño mínimo de este iframe debe de ser width="600" height="400" </a>

Cabe destacar que el uso de iframes conlleva limitaciones en el acceso al DOM del mismo, así como de políticas de origen. 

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
            <td><u>Parámetros</u></td>
            <td>-<u>url</u>: url del WMC<br>-<u>nombre</u>: nombre que aparecerá en el selector<br>ó<br>-<u>nombrePredefinido</u>: nombre de uno de los contextos predefinidos disponibles</td>
          </tr>
          <tr>
            <td colspan="2"><u>Ejemplo:</u> http://mapea4-sigc.juntadeandalucia.es/?wmcfile=http://www.callejerodeandalucia.es/wmc/context_cdau_callejero.xml*mapa,cdau_satelite</td>
          </tr>
<tr>
            <td rowspan="3"><b>wmcfile</b></td>
            <td colspan="2">indica el/los ficheros WMC a cargar</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td></ul></td>
          </tr>
          <tr>
            <td colspan="2"><b>Ejemplo:</b> xxdxdxdxd</td>
          </tr>
<tr>
            <td rowspan="3"><b>wmcfile</b></td>
            <td colspan="2">indica el/los ficheros WMC a cargar</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td><ul><li>p1</li><li>p2</li><li>p3</li></ul></td>
          </tr>
          <tr>
            <td colspan="2"><b>Ejemplo:</b> xxdxdxdxd</td>
          </tr>
<tr>
            <td rowspan="3"><b>wmcfile</b></td>
            <td colspan="2">indica el/los ficheros WMC a cargar</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td><ul><li>p1</li><li>p2</li><li>p3</li></ul></td>
          </tr>
          <tr>
            <td colspan="2"><b>Ejemplo:</b> xxdxdxdxd</td>
          </tr>
<tr>
            <td rowspan="3"><b>wmcfile</b></td>
            <td colspan="2">indica el/los ficheros WMC a cargar</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td><ul><li>p1</li><li>p2</li><li>p3</li></ul></td>
          </tr>
          <tr>
            <td colspan="2"><b>Ejemplo:</b> xxdxdxdxd</td>
          </tr>
<tr>
            <td rowspan="3"><b>wmcfile</b></td>
            <td colspan="2">indica el/los ficheros WMC a cargar</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td><ul><li>p1</li><li>p2</li><li>p3</li></ul></td>
          </tr>
          <tr>
            <td colspan="2"><b>Ejemplo:</b> xxdxdxdxd</td>
          </tr>
<tr>
            <td rowspan="3"><b>wmcfile</b></td>
            <td colspan="2">indica el/los ficheros WMC a cargar</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td><ul><li>p1</li><li>p2</li><li>p3</li></ul></td>
          </tr>
          <tr>
            <td colspan="2"><b>Ejemplo:</b> xxdxdxdxd</td>
          </tr>
<tr>
            <td rowspan="3"><b>wmcfile</b></td>
            <td colspan="2">indica el/los ficheros WMC a cargar</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td><ul><li>p1</li><li>p2</li><li>p3</li></ul></td>
          </tr>
          <tr>
            <td colspan="2"><b>Ejemplo:</b> xxdxdxdxd</td>
          </tr>
<tr>
            <td rowspan="3"><b>wmcfile</b></td>
            <td colspan="2">indica el/los ficheros WMC a cargar</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td><ul><li>p1</li><li>p2</li><li>p3</li></ul></td>
          </tr>
          <tr>
            <td colspan="2"><b>Ejemplo:</b> xxdxdxdxd</td>
          </tr>
<tr>
            <td rowspan="3"><b>wmcfile</b></td>
            <td colspan="2">indica el/los ficheros WMC a cargar</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td><ul><li>p1</li><li>p2</li><li>p3</li></ul></td>
          </tr>
          <tr>
            <td colspan="2"><b>Ejemplo:</b> xxdxdxdxd</td>
          </tr>
<tr>
            <td rowspan="3"><b>wmcfile</b></td>
            <td colspan="2">indica el/los ficheros WMC a cargar</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td><ul><li>p1</li><li>p2</li><li>p3</li></ul></td>
          </tr>
          <tr>
            <td colspan="2"><b>Ejemplo:</b> xxdxdxdxd</td>
          </tr>
<tr>
            <td rowspan="3"><b>wmcfile</b></td>
            <td colspan="2">indica el/los ficheros WMC a cargar</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td><ul><li>p1</li><li>p2</li><li>p3</li></ul></td>
          </tr>
          <tr>
            <td colspan="2"><b>Ejemplo:</b> xxdxdxdxd</td>
          </tr>
<tr>
            <td rowspan="3"><b>wmcfile</b></td>
            <td colspan="2">indica el/los ficheros WMC a cargar</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td><ul><li>p1</li><li>p2</li><li>p3</li></ul></td>
          </tr>
          <tr>
            <td colspan="2"><b>Ejemplo:</b> xxdxdxdxd</td>
          </tr>
<tr>
            <td rowspan="3"><b>wmcfile</b></td>
            <td colspan="2">indica el/los ficheros WMC a cargar</td>
          </tr>
          <tr>
            <td>Parámetros</td>
            <td><ul><li>p1</li><li>p2</li><li>p3</li></ul></td>
          </tr>
          <tr>
            <td colspan="2"><b>Ejemplo:</b> xxdxdxdxd</td>
          </tr>
        </tbody>
      </table>

