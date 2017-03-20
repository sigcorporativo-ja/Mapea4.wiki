**Mapea** es una librería javascript que ofrece un nivel de abstracción por encima de librerías base como Open Layers o Leaflet. A ese nivel más abstracto de Mapea se le conoce como 'fachada', y al nivel correspondiente a la librería específica se le llama 'implementación'. Como norma general, para importar los recursos de Mapea, solicitaremos los siguientes ficheros:  
```html
<!-- fichero estilos -->
<link href="http://mapea4-sigc.juntadeandalucia.es/assets/css/mapea.ol.min.css" rel="stylesheet" />

<!-- ficheros javascript -->
<script type="text/javascript" src="http://mapea4-sigc.juntadeandalucia.es/js/mapea.ol.min.js"></script>
<script type="text/javascript" src="http://mapea4-sigc.juntadeandalucia.es/js/configuration.js"></script>
```  
Hacerlo así garantiza que siempre estamos consumiendo la última versión de Mapea, que incluye una versión específica de la librería de mapas subyaciente.  

Como cualquier otra librería javascript, Mapea evoluciona a lo largo del tiempo, añadiendo nuevas funcionalidades, eliminando bugs, etc. Como regla general, las nuevas versiones de Mapea serán siempre retro compatibles con las versiones anteriores.  

Pero puede que la librería de mapas usada, al evolucionar, no cumpla esta premisa. Esto tendría la siguiente implicación: una nueva versión de Mapea que incluya nueva versión de la librería de mapas subyaciente, puede presentar incompatibilidades en un sistema que la integra, si en dicha integración se hubo accedido directamente al api de mapas de la implementación.  

Para ese escenario, Mapea presenta una política de versionado que asegura que sus recursos siempre estarán disponibles de una segunda manera: con el número de versión incluido en el nombre. Así, la importación de los recursos de una versión concreta de Mapea en nuestra página web podría ser por ejemplo la siguiente:  
```html
<!-- fichero estilos -->
<link href="http://mapea4-sigc.juntadeandalucia.es/assets/css/mapea-4.0.3.ol.min.css" rel="stylesheet" />

<!-- ficheros javascript -->
<script type="text/javascript" src="http://mapea4-sigc.juntadeandalucia.es/js/mapea-4.0.3.ol.min.js"></script>
<script type="text/javascript" src="http://mapea4-sigc.juntadeandalucia.es/js/configuration.js"></script>
``` 
Este ejemplo garantiza siempre el uso de la v4.0.3 de Mapea, y de la v3.11 de Open Layers asociada. Cuando apareciesen nuevas versiones de Mapea, el integrador decidirá cuándo actualizar, con tiempo de verificar la compatibilidad con su sistema **en caso de que existieran usos directos de la librería base**.