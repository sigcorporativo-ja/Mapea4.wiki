A partir de la v6.0.0, Mapea ofrece un api rest que facilita la obtención de los [Plugins incluidos en el core](https://github.com/sigcorporativo-ja/Mapea4/wiki/Plugins) (ficheros .js y .css), asociados a una versión concreta de Mapea:

[https://mapea4-sigc.juntadeandalucia.es/mapea/api/actions/resourcesPlugins? ](https://mapea4-sigc.juntadeandalucia.es/mapea/api/actions/resourcesPlugins? ) 

Acepta los siguientes parámetros:
* **name**: Nombre del plugin.
* **version**: Versión de Mapea para la que se desea el plugin.
* **type**: extensión deseada, puede ser _css_ o _js_.

Así por ejemplo, para obtener los ficheros .js y .css del plugin de _geosearch_ compatible con Mapea versión _5.1.0_, podríamos hacer las siguientes llamadas:

[https://mapea4-sigc.juntadeandalucia.es/mapea/api/actions/resourcesPlugins?name=geosearch&version=5.1.0&type=css](https://mapea4-sigc.juntadeandalucia.es/mapea/api/actions/resourcesPlugins?name=geosearch&version=5.1.0&type=css)

[https://mapea4-sigc.juntadeandalucia.es/mapea/api/actions/resourcesPlugins?name=geosearch&version=5.1.0&type=js](https://mapea4-sigc.juntadeandalucia.es/mapea/api/actions/resourcesPlugins?name=geosearch&version=5.1.0&type=js)

En una página html, puede llamarse a resourcesPlugin directamente como origen de los tags de importación correspondientes:

```html
<!-- fichero css -->
<link href="https://mapea4-sigc.juntadeandalucia.es/mapea/api/actions/resourcesPlugins?name=geosearch&version=5.1.0&type=css" rel="stylesheet" />

<!-- ficheros javascript -->
<script type="text/javascript" src="https://mapea4-sigc.juntadeandalucia.es/mapea/api/actions/resourcesPlugins?name=geosearch&version=5.1.0&type=js"></script>
```
La importación de los ficheros también puede seguir haciéndose directamente como hasta ahora.