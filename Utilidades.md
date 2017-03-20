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
El mapa dispone de un objeto Popup que puede gestionarse de la siguiente manera:  
```javascript  
// Acceso
var popup = mapajs.getPopup();
// Eliminación
mapajs.removePopup();
```
Para construirlo, necesitamos una pestaña con el contenido, y unas coordenadas para añadirlo al mapa:  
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
doc API: [M.Popup](http://mapea4-sigc.juntadeandalucia.es/doc/M.Popup.html)  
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

//Hacemos una peticón get con M.remote
  M.remote.get("http://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCoordenadas.asmx/Consulta_RCCOOR",
{'SRS':mapajs.getProjection().code,
'Coordenada_X':e.coordinate[0],
'Coordenada_Y':e.coordinate[1]}).then(function(res){
  	alert(res.text);
  });
});
```
Ejemplo de uso: http://jsfiddle.net/sigcJunta/uh3gp5h1/