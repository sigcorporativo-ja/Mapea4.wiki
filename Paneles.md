Mapea proporciona una serie de paneles que facilitan la distribución de herramientas y controles sobre el mapa. Para crear uno de estos paneles se proporciona el objeto del tipo _M.ui.Panel_:

```javascript
var panelExtra = new M.ui.Panel('toolsExtra', {
  "collapsible": true,
  "className": 'm-tools',
  "collapsedButtonClass": 'g-cartografia-herramienta',
  "position": M.ui.position.TL
});
panelExtra.addControls([new M.control.Location()]);
mapajs.addPanels([panelExtra]);
```
* **collapsible:** indica si se podrá contraer (true) o no (false)
* **className:** clase CSS que se usará para los estilos del panel
* **collapsedButtonClass:** clase CSS que definirá el icono del panel contraído. No es obligatorio y si no se indica, por defecto mostrará una flecha en la dirección de despligue
* **position:** establece la posición del panel y puede tomar los siguientes valores:

     Valor | Descripción
     ---|---
     M.ui.position.TL | Arriba a la izquierda
     M.ui.position.TR | Arriba a la derecha
     M.ui.position.BR | Abajo a la derecha
     M.ui.position.BL | Abajo a la izquierda

[Ejemplo en jsFiddle](http://jsfiddle.net/sigcJunta/d26r3v74/)

Doc API: [M.ui.Panel](http://mapea4-sigc.juntadeandalucia.es/doc/M.ui.Panel.html)