Los **eventos** son disparadores que permiten al programador conocer cuándo ha ocurrido un suceso determinado, de manera que pueda actuar en consecuencia. Estos son los eventos que maneja Mapea:  

**Asociados al mapa y a las capas**
  
Evento | Descripción | Evento | Descripción
--- | --- | --- | --- |
_M.evt.ADDED_LAYER_ | Se ha añadido una capa  | _M.evt.ADDED_WFS_ | Se ha añadido una capa WFS   
_M.evt.ADDED_WMC_ | Se ha añadido un wmc | _M.evt.ADDED_WMTS_ | Se ha añadido una capa WMTS  
_M.evt.ADDED_KML_ | Se ha añadido una capa KML | _M.evt.LOAD_ | * evento de capa vectorial: Se han cargado los features de la capa. <br> * Sobre WMC: Se ha activado el WMC.  
_M.evt.ADDED_WMS_ | Se ha añadido una capa WMS | _M.evt.COMPLETED_ | Se ha completado la definición interna del mapa. Requiere capa base.  
_M.evt.CHANGE_PROJ_ | Ha cambiado la proyección del mapa | _M.evt.CHANGE_WMC_ | Ha cambiado el wmc activo. 
_M.evt.CLICK_ | Se ha hecho click en el mapa (captura coordenadas) |_M.evt.CHANGE_STYLE_ |  * evento de capa vectorial: Ha cambiado el estilo de la capa. <br> * evento de feature: Ha cambiado el estilo del feature.  
_M.evt.REMOVED_LAYER_ | (v5.1.0+) evento de mapa: se ha eliminado una capa del mapa.| _M.evt.REMOVED_FROM_MAP_ | (v5.2.0+) evento de capa: se ha eliminado una capa del mapa  
_M.evt.CHANGE_ZOOM_ | (v6.1.0+) evento de mapa: Se ha producido un cambio en el nivel de zoom | _M.evt.POPUP_ADDED_ | (6.2.0+) evento de mapa: Se ha añadido un Popup al mapa  
_M.evt.POPUP_REMOVED_ | (v6.2.0+) evento de mapa: Se ha eliminado un Popup de mapa | _M.evt.LAYER_VISIBILITY_CHANGE_ | (6.4.0+) evento de capa: Ha cambiado la visibilidad de la capa. El evento contiene booleano indicando nueva visibilidad   

> :bulb: <a> Para asociar un evento, se usa el método _**.on(evento,accion)**_, y para desasociarlo, se usa _**.un(evento,accion)**_</a>

``` javascript
// Declaramos directamente las acciones que realizar en el evento
mapajs.on(M.evt.ADDED_LAYER, function() {
  console.log('Evento M.evt.ADDED_LAYER: se ha añadido una capa al mapa');
});

// O mediante una funcion definida
function mostrarMensajeEvento() {
    M.dialog.info('el evento ha ocurrido');
}
mapajs.on(M.evt.ADDED_WFS, mostrarMensajeEvento);

// El evento de carga de WFS es util cuando queremos procesar los features
wfslayer.on(M.evt.LOAD, function(features) {
  console.log("Evento M.evt.LOAD: se ha cargado la capa WFS en el mapa con los elementos:", features);
});
```
[Ver ejemplo en JSFiddle](https://jsfiddle.net/sigcJunta/epmnnyoo/)
  
**Asociados a los paneles**

Evento | Descripción  
--- | --- |
M.evt.ADDED_TO_MAP | El panel se ha añadido al mapa  
M.evt.SHOW | El panel se ha abierto  
M.evt.HIDE | El panel se ha ocultado  

**Asociados a los controles**  

Evento | Descripción
--- | --- |
M.evt.ADDED_TO_PANEL  | El control se ha añadido al panel
M.evt.ACTIVATED | El control se ha activado 
M.evt.DEACTIVATED | El control se ha desactivado

Ejemplo
``` javascript
newControl.on(M.evt.ACTIVATED,function(){console.log('Control Activado');});
```
[Ver ejemplo en JSFiddle](https://jsfiddle.net/sigcJunta/hxj87wdd/)

**Asociados a los paneles**  

Evento | Descripción
--- | --- |
M.evt.ADDED_TO_MAP  | El plugin se ha añadido al mapa  

**Asociados a la interacción con features**  
Estos eventos devuelven siempre un Array con los features objeto del mismo, ya que es posible, según
 la ubicación de los features y el nivel de zoom, que la selección o el desplazamiento se realice en múltiples
 features simultáneamente.   

Evento | Descripción
--- | --- |
M.evt.SELECT_FEATURES | Se ha seleccionado un feature
M.evt.UNSELECT_FEATURES | Un feature ha perdido la selección
M.evt.HOVER_FEATURES | El cursor pasa por encima de un feature
M.evt.LEAVE_FEATURES | El cursor abandona un feature

Ejemplo
``` javascript
var capaKML = new M.layer.KML(
"KML*Arboleda*http://mapea4-sigc.juntadeandalucia.es/files/kml/*arbda_sing_se.kml*true");
// Los features sobre los que se pinche se devuelven en un Array
capaKML.on(M.evt.SELECT_FEATURES, function(features) { 
alert("Se han seleccionado los features: ", features); });
```

**Asociados a un Popup**
  
Evento | Descripción | Evento | Descripción
--- | --- | --- | --- |
_POPUP_ADDED_TAB_ | (V6.2.0+) Se ha añadido una pestaña al popup  | _POPUP_REMOVED_TAB_ | (V6.2.0+) Se ha eliminado una pestaña del popup   


**Otros**  

Evento | Descripción
--- | --- |
M.evt.DESTROY | Se ha lanzado el método Destroy del elemento  


**FeatureHandler**  
 
El objeto mapa posee un gestor de eventos llamado **FeatureHandler** desde el que se puede activar y desactivar la selección de features específicos, así como añadir o eliminar una capa vectorial de la gestión de eventos vectoriales:  

``` javascript
// Array de features a seleccionar, capa que los contiene y evt opcional
mapajs.getFeatureHandler().selectFeatures([feature],layer,{});
// Array de features a deseleccionar, capa que los contiene y evt opcional
mapajs.getFeatureHandler().unselectFeatures([feature],layer,{});
// Eliminar una capa del gestor implica no poder usar los metodos
// anteriores sobre sus features
mapajs.getFeatureHandler().removeLayer(layer);
```
Esto simplemente marca los features como seleccionados/deseleccionados, por lo que cualquier comportamiento adicional asociado a la selección que se desee, tales como cambio de estilo, apertura de bocadillo, etc. deben ser gestionados adicionalmente. [Ver ejemplo en JSFiddle](https://jsfiddle.net/sigcJunta/7z1xpnga/)   