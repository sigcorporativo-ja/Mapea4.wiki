**WMC** (Web Map Context, o Web View Context) es un [estándar de definición de mapas OGC](http://www.opengeospatial.org/standards/wmc?iframe=true&width=100%&height=100%). Trabajar con capas WMS independientes puede ser suficiente en muchos casos, pero si manejamos un número elevado de las mismas, o si queremos personalizar comportamientos tales como activación/desactivación de visibilidad por escala o personalización de la leyenda, es conveniente agruparlas en un único **contexto de mapas**.

El siguiente es un wmc que incluye 44 capas, y es el wmc que utiliza Mapea por defecto en caso de que no se le indiquen otras capas que mostrar: [http://www.callejerodeandalucia.es/wmc/context_cdau_callejero.xml](http://www.callejerodeandalucia.es/wmc/context_cdau_callejero.xml) 

Para construir un mapa a partir de uno o varios wmc, basta con indicar al constructor su _url_, y un _nombre_ o alias para cada uno. **El único requisito es que dichas url sean públicas**:

``` javascript 
mapajs = M.map({
  container: 'map',
  controls: ["layerswitcher"],
  wmcfiles: ['http://www.callejerodeandalucia.es/wmc/context_cdau_callejero.xml*Mapa']
});
```  
> <img src="http://www.juntadeandalucia.es/servicios/madeja/sites/all/themes/madeja/images/main-message-img.png" width="8" height="12"><a> Este ejemplo tiene el control de **leyenda**! permite activar/desactivar las capas, y muestra la imagen de la leyenda que cada una tenga asociada. Consulta la sección de [**Controles**](https://github.com/sigcorporativo-ja/Mapea4/wiki/Controles) para saber más. </a>

También puede añadirse mediante el método _addWMC_:
``` javascript 
var miWmc = new M.layer.WMC({
  url: 'http://www.callejerodeandalucia.es/wmc/context_cdau_satelite.xml',
  name: 'Satélite'
});
mapajs.addWMC(miWmc);
```  
[Ejemplo funcional en JSFiddle](http://jsfiddle.net/9m0evedb/)

Si navegamos por el mapa y nos vamos acercando, podremos ver como hay capas que aparecen/desaparecen según la escala, como es el caso de las calles y los portales, que no tienen sentido mostrar en escalas pequeñas. Esto es posible como comentábamos gracias al uso de _maxScaleDenominator_ y _minScaleDenominator_ dentro del wmc.

Como se ve también en el ejemplo anterior, si en un mapa se añade más de un contexto, aparece un **selector de contextos** con el que el usuario puede seleccionar el que desea activar en cada momento.

**Contextos predefinidos**

Mapea incluye como contextos predefinidos los tres contextos creados para el Callejero Digital de Andalucía Unificado. Para usarlos, basta con indicar su nombre, no es necesario conocer las urls de los mismos:
* CDAU : cdau 
* Satélite (Ortofoto): cdau_satelite  
* Híbrido: cdau_hibrido  

``` javascript 
var mapajs = M.map({
	container:"map",
  wmcfiles:["cdau","cdau_satelite","cdau_hibrido"],
});
```

**Otras capas**  

Un mapa puede combinar wmc y capas (WMS, WFS, etc.) tanto como quiera. Al cambiar de contexto, seguirán respetándose las capas que se han añadido externamente al mismo.

doc API: [M.layer.WMC](http://mapea4-sigc.juntadeandalucia.es/doc/M.layer.WMC.html)