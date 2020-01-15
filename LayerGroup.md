:information_source: Disponible a partir de la **v5.1.0** de Mapea :information_source:  

Mapea contempla en su modelo de datos el concepto de **Agrupación de Capas** o **Layer Group**. Esta agrupación nace con el fin de facilitar la gestión de aquellas capas que, por cuestiones conceptuales u organizativas, deban alojarse dentro a un mismo contenedor, proporcionando una serie de métodos para su manipulación. 

```javascript
// Creación de un LayerGroup
let layerGroup1 = new M.layer.LayerGroup({
  id: 'id_grupo_1',
  title:  'Grupo 1',
  collapsed: true,
  zIndex: 100000,
  children: [provincias, campamentos, capaWMS],
  order: 0
 }
);
``` 
Donde:  

- **id**: Identificador interno de la agrupación.
- **title**: Identidicador externo, que generalmente se muestra al usuario.
- **children**: Array con las capas que se desea agrupar.
- **collapsed**: _opcional_ Booleano que indica si ante un posible TOC la agrupación debiera aparecer inicialmente plegada (true) o desplegada (false).
- **zIndex**: _opcional_ Zindex de la agrupación. Las capas internas parten de este valor.
- **order**: _opcional_ Orden de la agrupación en un posible TOC.

[Ejemplo funcional en JSFiddle](https://jsfiddle.net/sigcJunta/61mrxsjb/)  

Un LayerGroup puede contener y combinar capas WMS y vectoriales, tal y como puede comprobarse en el ejemplo funcional anterior. 

El control Layerswitcher de Mapea, que añade un TOC al mapa, contemppla en su interfaz la existencia de posibles agrupaciones, y permite gestionar las visibilidades de las capas agrupadas de manera individual o por agrupación. Sin embargo, es importante destacar que la existencia de LayerGroup atiende a escenarios que van más allá de la mera organización visual de las capas en un TOC, por lo que desde el api se proporcionan también los siguentes métodos para trabajar con agrupaciones de capas:

```javascript
// El metodo getLayers del mapa sigue devolviendo únicamente Capas:
let todasLasCapas =  mapajs.getLayers();

// Si deseamos un array con las agrupaciones:
let agrupaciones = mapajs.getLayerGroup();

// Obtener los elementos dentro de una agrupación:
let hijos = lyGroup.getChildren();

// Sacar una capa de la agrupación
lyGroup.ungroup(provincias);

// Activar o desactivar todas los elemetnos de la agrupación a la vez
lyGroup.setVisible(false);
``` 
Los métodos _addChild, addChildren, deleteChild_ y _deleteChildren_ permiten gestionar los hijos o capas de una agrupación.
