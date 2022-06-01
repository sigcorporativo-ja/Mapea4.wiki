**Diálogos**  
Permite crear diálogos modales de tres tipos: informativos, de error o de éxito de operación:  
```javascript  
M.dialog.info('Mensaje informativo'); // color azul
M.dialog.error('Mensaje de error'); // color rojo
M.dialog.success('Mensaje de éxito'); // color verde
```
Cada tipo de diálogo tiene asociado un color diferente, y se cierran cuando el usuario pincha el botón de aceptar. Además, devuelven un **promise** para poder manipularlo, como por ejemplo controlar el momento en que el usuario lo pinche, si así se desea:  

```javascript  
M.dialog.info('Mensaje informativo').then(function(){
	$(".m-dialog button").first().on("click",function(){
  	alert("botón de diálogo pinchado");
  });
```
***
  
**Popups**  
Los popups representan bocadillos, asociados a unas coordenadas, que ofrecen información al usuario, por ejemplo cuando se pincha en un punto del mapa donde existe información vectorial. El objeto Popup puede gestionarse de la siguiente manera:  
```javascript  
// Acceso
var popup = mapajs.getPopup();
// Eliminación
mapajs.removePopup();
```
El constructor acepta los siguientes parámetros:
* **panMapIfOutOfView**: _Opcional_ - booleano que indica si queremos que la vista cambie automáticamente para incluir al popup en caso de que este se encuentre fuera de la misma (por defecto _true_), o no (_false_).

Necesitamos una pestaña con el contenido, y unas coordenadas para añadirlo al mapa:  
```javascript  
// Creamos un objeto tab 
  var featureTabOpts = {
    'icon': 'g-cartografia-pin',
    'title': 'Título de la pestaña',
    'content': 'Código html que se quiere mostrar en la pestaña'
  };
  // Creamos el Popup y le añadimos la pestaña
  popup = new M.Popup();
  popup.addTab(featureTabOpts);
  // Finalmente se añade al mapa, especificando las Coordenadas
  mapajs.addPopup(popup, [240829,4143088]);
});
```
Un popup puede tener tantas pestañas como se desee.  

v5.1.0+ Se puede además configurar Mapea para que los popups muestren un enlace "_**llévame allí**_" que abra la navegación google maps a las coordenadas seleccionadas. Para activar dicha acción:  
```javascript  
M.Popup.options.takeMeThere = true;
```  

doc API: [M.Popup](https://mapea4-sigc.juntadeandalucia.es/mapea/doc/module-M_Popup-Popup.html)  
***
**Remote**

Mapea incluye un mecanismo para realizar peticiones AJAX, haciendo uso de proxy si este está configurado, evitando de esta forma tener que escribir todo el código para hacer la petición o tener que hacer uso de más librerías que facilitan esta tarea.

```javascript
//Creamos el mapa
var mapajs = M.map({
  container: "map",
  wmcfiles: ["cdau"]
});

mapajs.getMapImpl().on('click',function(e){

// Hacemos una peticón GET con M.remote
  M.remote.get("http://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR",
{'SRS':mapajs.getProjection().code,
'Coordenada_X':e.coordinate[0],
'Coordenada_Y':e.coordinate[1]}).then(function(res){
  	console.log(res.text);
  });

// Una peticion POST
  let url = 'http://www.ieca.junta-andalucia.es/geoserver-ieca/topp/wfs?';
  let request = '<wfs:GetFeature service="WFS"  version="1.0.0"' +
    '  outputFormat="json"' +
    '  xmlns:topp="http://www.openplans.org/topp"' +
    ' xmlns:wfs="http://www.opengis.net/wfs"' +
    '  xmlns:ogc="http://www.opengis.net/ogc"' +
    ' xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"' +
    '  xsi:schemaLocation="http://www.opengis.net/wfs' +
    '  http://schemas.opengis.net/wfs/1.0.0/WFS-basic.xsd">' +
    '<wfs:Query typeName="topp:andprov">' +
    '</wfs:Query>' +
    '</wfs:GetFeature>';

  M.remote.post(url, request).then(res => console.log(JSON.parse(res.text)))
});
```
Ejemplo de uso: https://jsfiddle.net/sigcJunta/uh3gp5h1/  
***  
**M.utils**  
La clase M.utils contiene múltiples funciones de utilidad, como las siguientes:  

**getOpacityFromRgba** y **getRgba**  
_getOpacityFromRgba_ obtiene la transparencia de un valor rgba. Esto facilita su aplicación como opacidad en la simbología de Mapea, que sigue el estándar SLD, en escenarios donde se use un componente que trabaje en rgba. El proceso inverso lo realiza la función _getRgba_:
```javascript  
let opacity = M.utils.getOpacityFromRgba("rgba(255,0,0,0.5)"); //0.5
let rgba = M.utils.getRgba("#FF0000",0.5); //rgba(255,0,0,0.5)
```

**beautifyString**  
Una operación muy frecuente a realizar en los visores de mapas es el formateo de campo o atributos de las capas para hacerlos más legibles en operaciones como identify. La función **M.utils.beautifyString** ofrece precisamente eso, aplicando las siguientes operaciones:  

1. Pasar a minúsculas.
2. Eliminar espacios en blanco.
3. Pasar primer caracter a mayúsculas.
4. Reemplazar '_' por espacios en blanco.
5. Reducir el número de espacios seguidos.
6. Pasar a camel case.
7. Pasar a minúsculas algunas palabras conocidas.