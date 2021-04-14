Mapea proporciona una serie de paneles que facilitan la organización de plugins y controles sobre el mapa. Para crear uno de estos paneles se proporciona el objeto del tipo _M.ui.Panel_:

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
* **collapsible:** indica si se podrá contraer (true) o no (false).
* **className:** clase CSS que se usará para los estilos del panel.  
Es posible especificar varias clases de manera que se puedan extender las existentes con las personalizaciones que se deseen, bastaría con definir los estilos deseados en nuestro _css_ e importarlo después del de Mapea:  

    ```javascript
    "className": 'm-tools m-tools-extra'
    ```
    ```css
    .m-tools-extra > button.m-panel-btn {
      color: #f00819;
      background-color: #ffffff;
    }
    ```  
* **collapsedButtonClass:** clase CSS que definirá el icono del panel contraído. No es obligatorio y si no se indica, por defecto mostrará una flecha en la dirección de despligue.
* **position:** establece la posición del panel y puede tomar los siguientes valores:

     Valor | Descripción
     ---|---
     M.ui.position.TL | Arriba a la izquierda
     M.ui.position.TR | Arriba a la derecha
     M.ui.position.BR | Abajo a la derecha
     M.ui.position.BL | Abajo a la izquierda
  
**Gestión de paneles**  
En cualquier momento pueden recuperarse los paneles existentes en el mapa, filtrando por el nombre si así se desea:  
 ```javascript
    var panel = mapajs.getPanels('miPanel')[0];
 ```

Además de en el constructor, se puede manipular el estilo del panel accediendo directamente su template:    
 ```javascript
    panel.getTemplatePanel().style.backgroundColor = "red";
 ```  
Los paneles pueden abrirse/cerrarse mediante instrucciones a través de sus métodos **_open()_** y **_collapse()_** respectivamente.  

Los paneles son contendores directos de [controles](https://github.com/sigcorporativo-ja/Mapea4/wiki/Controles-b%C3%A1sicos), ya sean básicos o de plugins, y pueden obtenerse así:  
 ```javascript
    var controles = panel.getControls();
 ```


[Ejemplo en jsFiddle](https://jsfiddle.net/sigcJunta/d26r3v74/)

Doc API: [M.ui.Panel](https://mapea4-sigc.juntadeandalucia.es/mapea/doc/module-M_ui_Panel-Panel.html)