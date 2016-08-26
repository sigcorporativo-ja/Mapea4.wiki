Los controles _básicos_ se especifican mediante el parámetro '_controls_' en el constructor del mapa, o llamando al método _.addControls_ del mismo. En ambos casos pueden especificarse como cadenas o como objetos:  

```javascript
mapajs = M.map({
     container:"map",
     controls:['scale','location','layerswitcher','mouse']
});
``` 
```javascript
mapajs.addControls(['scale','location','layerswitcher']);

mapajs.addControls([
    new M.control.Mouse(),
    new M.control.OverviewMap()]);
``` 
Estos son los controles básicos que incluye Mapea:

- **Panzoombar**: Añade una barra de desplazamiento para acercarse/alejarse del mapa.
- **LayerSwitcher**: Incluye un árbol de contenidos (TOC) replegable al mapa. En ese árbol se mostrarán las capas según el nombre público que se les haya dado en su construcción. Para las capas WMS, mostrará además la leyenda que la operación _GetLegendGraphic_. 
 
> <img src="http://www.juntadeandalucia.es/servicios/madeja/sites/all/themes/madeja/images/main-message-img.png" width="8" height="12"><a> En los [WMC](https://github.com/sigcorporativo-ja/Mapea4/wiki/WMC), la presencia o no de una capa en el TOC viene establecida por el tag _**displayInLayerSwitcher**_, así como su leyenda por _**LegendURL**_.</a>

- **OverviewMap**: añade un mapa de ubicación, donde se representa la capa base a una escala menor.  
- **Scale**, **ScaleLine**: añade escalas numérica y gráfica respectivamente.    
- **Mouse**: muestra las coordenadas de la posición donde se encuentre el puntero del ratón.  

> <img src="http://www.juntadeandalucia.es/servicios/madeja/sites/all/themes/madeja/images/main-message-img.png" width="8" height="12"><a> Las coordenadas no aparecen en dispositivo móviles, ya que se manejan con eventos táctiles, no con ratón.</a>  

- **Location**: Añade un botón de centrado en la posición del usuario.
- **GetFeatureInfo**: Añade la herramienta de consulta de información sobre capas WMS a través de su servicio getFeatureInfo. Por defecto, espera Html como formato de respuesta. Otros formatos soportados son '_gml_' y '_plain_':

```javascript
mapajs.addControls(new M.control.GetFeatureInfo('gml'));
``` 


doc API: [M.Control](http://mapea4-sigc.juntadeandalucia.es/doc/M.Control.html)