Con Mapea4 se pueden establecer **filtros en las capas vectoriales** que permiten comprobar si los elementos (features) cumplen o no con determinadas condiciones. Los filtros actualmente implementados son:

#### Filtros alfanuméricos

Filtro | Descripción | 
--- | --- |
_M.filter.AND_ | Condición Y 
_M.filter.OR_ | Condición O
_M.filter.NOT_ | Condición NO
_M.filter.EQUAL_ | Condición IGUAL
_M.filter.LIKE_ | Condición de PATRÓN
_M.filter.LT_ | Condición MENOR QUE
_M.filter.GT_ | Condición MAYOR QUE
_M.filter.LTE_ | Condición MENOR O IGUAL QUE
_M.filter.GTE_ | Condición MAYOR O IGUAL QUE

``` javascript
let mapajs = M.map({
   container: "map",
   wmcfile: "callejero",
   controls: ["layerswitcher"]
 });

let lyProvincias = new M.layer.WFS({
   url: "http://geostematicos-sigc.juntadeandalucia.es/geoserver/tematicos/ows?",
   namespace: "tematicos",
   name: "Provincias",
   legend: "Provincias",
   geometry: 'MPOLYGON'
 });

//Filtro por atributo nombre
let filterEqual = M.filter.EQUAL("nombre", "Sevilla");
lyProvincias.setFilter(filterEqual);

mapajs.addLayers(lyProvincias);
```

#### Filtros espaciales

Filtro | Descripción | 
--- | --- |
_M.filter.spatial.CONTAIN_ | Comprueba que el un elemento A esté dentro de otro B
_M.filter.spatial.DISJOINT_ | Comprueba que los elementos A y B no tengan ningún punto en común
_M.filter.spatial.WITHIN_ | Comprueba que el elemento B esté dentro de A
_M.filter.spatial.INTERSECT_ | Comprueba si los elementos A y B tienen puntos en común

