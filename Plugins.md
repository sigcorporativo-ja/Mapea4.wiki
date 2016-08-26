Los **plugins** ofrecen funcionalidades específicas que, a diferencia de los [controles básicos](https://github.com/sigcorporativo-ja/Mapea4/wiki/Controles), suelen usarse sólo en escenarios concretos, por lo que se separan del _core_ o núcleo principal de Mapea para no penalizar con su descarga a quien no los necesite. Algunos ejemplos son el plugin de impresión, búsquedas en lenguaje natural, o edición wfst.

Por esa razón, cada plugin tiene sus propios ficheros de recursos, que deben importarse junto a los del core de Mapea, tal como se indica en la sección de [primeros pasos de esta wiki](https://github.com/sigcorporativo-ja/Mapea4/wiki/Primeros-pasos).

Los plugins existentes están disponibles en la siguiente carpeta del repositorio:  
[https://github.com/sigcorporativo-ja/Mapea4/tree/master/mapea-js/src/plugins](https://github.com/sigcorporativo-ja/Mapea4/tree/master/mapea-js/src/plugins)  

En la carpeta principal de cada uno existe un fichero README.md que lo documenta: _descripción_, _ficheros de recursos_ y _ejemplos_.

Existen unas normas y pautas establecidas para el desarrollo de plugins, que garantizan homogeneidad en su estructura interna, y facilitan el desarrollo de nuevos componentes. Estas normas y pautas están recogidas con detalle en la  **guía de desarrollo de plugins**.

doc API: [M.Plugin](http://mapea4-sigc.juntadeandalucia.es/doc/M.Plugin_.html)