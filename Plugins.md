Los **plugins** son organizaciones funcionales de uno o más controles que ofrecen utilidades específicas que, a diferencia de los [controles básicos](https://github.com/sigcorporativo-ja/Mapea4/wiki/Controles), suelen usarse sólo en escenarios concretos, por lo que se separan del _core_ o núcleo principal de Mapea para no penalizar con su descarga a quien no los necesite. Algunos ejemplos son el plugin de impresión, búsquedas en lenguaje natural, o edición wfst.

Por esa razón, cada plugin tiene sus propios ficheros de recursos, que deben importarse junto a los del core de Mapea, tal como se indica en la sección de [primeros pasos de esta wiki](https://github.com/sigcorporativo-ja/Mapea4/wiki/Primeros-pasos).

El [conjunto de plugins incluidos en el core de Mapea](https://github.com/sigcorporativo-ja/Mapea4/tree/master/mapea-js/src/plugins) es el siguiente:

Plugin | Descripción
---|---
[attributetable](https://github.com/sigcorporativo-ja/Mapea4/tree/master/mapea-js/src/plugins/attributetable) | Muestra los elementos de las capas vectoriales en una tabla
[autocomplete](https://github.com/sigcorporativo-ja/Mapea4/tree/master/mapea-js/src/plugins/autocomplete) | Autocompletado en base a un servicio REST
[geosearch](https://github.com/sigcorporativo-ja/Mapea4/tree/master/mapea-js/src/plugins/geosearch) | Buscador de elementos espaciales a través de un servicio de Geobúsquedas
[geosearchbylocation](https://github.com/sigcorporativo-ja/Mapea4/tree/master/mapea-js/src/plugins/geosearchbylocation) | Buscador de elementos espaciales a través de un servicio de Geobúsquedas basado en la ubicación del usuario
[measurebar](https://github.com/sigcorporativo-ja/Mapea4/tree/master/mapea-js/src/plugins/measurebar) | Herramienta de medición de áreas y distancias  
[printer](https://github.com/sigcorporativo-ja/Mapea4/tree/master/mapea-js/src/plugins/printer) | Impresión en alta resolución del mapa
[searchstreet](https://github.com/sigcorporativo-ja/Mapea4/tree/master/mapea-js/src/plugins/searchstreet) | Buscador de vías y portales  
[searchstreetgeosearch](https://github.com/sigcorporativo-ja/Mapea4/tree/master/mapea-js/src/plugins/searchstreetgeosearch) | Integra el plugin de geosearch y el de searchstreet, permitiendo realizar búsquedas naturales  
[streetview](https://github.com/sigcorporativo-ja/Mapea4/tree/master/mapea-js/src/plugins/streetview) | Permite visualizar la posición mediante el servicio StreetView de Google
[wfstcontrols](https://github.com/sigcorporativo-ja/Mapea4/tree/master/mapea-js/src/plugins/wfstcontrols) | Herramientas de edición WFST

En la carpeta principal de cada uno existe un fichero README.md que lo documenta: _descripción_, _ficheros de recursos_ y _ejemplos_.  

Existen plugins adicionales externos al core de Mapea, desarrollados tanto por el propio proyecto SIGCorporativo como por terceros. La distribución y características de estos variará según el desarrollador. El siguiente repositorio pretende recoger dichos plugins:

https://github.com/sigcorporativo-ja/mapea-plugins

**Estructura interna**

Existen unas normas y pautas establecidas para el desarrollo de plugins, que garantizan homogeneidad en su estructura interna, y facilitan el desarrollo de nuevos componentes. Estas normas y pautas están recogidas con detalle en la  **[guía de desarrollo de plugins](https://github.com/sigcorporativo-ja/mapea-create-plugin/wiki)**.  

El mapa gestiona los plugins a través de los siguientes métodos:  
```javascript
// Añadir plugin al mapa
var p = new M.plugin.NombrePlugin();
mapajs.addPlugin(p);

// Obtener plugins del mapa
var arrayPlugins = mapajs.getPlugins();

// Eliminar plugin del mapa
mapajs.removePlugins(p);
```
A partir de la v5.1.0 de Mapea, los plugins del core incluyen el método **_.getMetadata()_**, para consultar información sobre el mismo, siendo los metadatos que ofrece aquellos que se incluyen por defecto en el arquetipo:  
```javascript
console.log(plugin.getMetadata());

{
  "name": "Searchstreet",
  "description": "Plugin para la búsqueda de vías en los WS del CDAU",
  "text": "",
  "version": "2.0.0",
  "date": "11/10/2019",
  "author": "Junta de Andalucía",
  "org": "Junta de Andalucía",
  "tags": "mapea,plugin",
  "icon": "./facade/assets/icons/icons.svg"
   ...
}
```  

doc API: [M.Plugin](http://mapea4-sigc.juntadeandalucia.es/doc/M.Plugin_.html)