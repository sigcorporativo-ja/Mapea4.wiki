**Opciones de personalización**

Mapea4 implementa por defecto una serie de propiedades que permiten personalizar el mapa a visualizar. Estas opciones son:

Parámetro | Descripción 
--- | --- |
**zoom** | nivel de zoom del mapa 
**bbox** | encuadre de visualización del mapa 
**maxExtent** | máxima extensión permitida; a diferencia del _bbox_, no permite navegar fuera de los límites establecidos
**projection** | proyección de visualización del mapa
**center** | punto central del mapa 
**label** | popup con el texto indicado en una coordenada especificada o, en su defecto, en el centro (_center_) establecido del mapa
Cada uno de estos parámetros puede especificarse directamente en el constructor o bien a través de su método _setter_ correspondiente, al igual que puede obtenerse su valor actual con su método _getter_

### zoom
```javascript
mapajs.setZoom(5);
```
```javascript
var zoom = mapajs.getZoom();
```
### bbox
```javascript
mapajs.setBbox([323020,4126873,374759,4152013]);
```
```javascript
var bbox = mapajs.getBbox();
```
### maxExtent
```javascript
mapajs.setMaxExtent ([323020,4126873,374759,4152013]);
```
```javascript
var maxExtent = mapajs.getMaxExtent();
```
### projection
```javascript
mapajs.setProjection ("EPSG:4326*d");
```
```javascript
var projection = mapajs.getProjection();
```
### center
```javascript
mapajs.setCenter({x:211000,
		          y:4040000,
                  draw: true});

```
> <img src="http://www.juntadeandalucia.es/servicios/madeja/sites/all/themes/madeja/images/main-message-img.png" width="8" height="12"><a> El parámetro _draw_ indica si queremos añadir una chincheta en el punto central establecido</a>

```javascript
var center mapajs.getCenter();

```
### label
```javascript
mapajs.addLabel("texto <b>con html</b>",[211000, 4040000]);

//sin especificar coordenada, se añade en el centro establecido
mapajs.addLabel("texto <b>con html</b>"); 

//para eliminarla
mapajs.removeLabel();
```
```javascript
var label = mapajs.getLabel();
```

Se puede ver un ejemplo funcional en [jsFiddle](https://jsfiddle.net/sigcJunta/s5Ls1dj5/)