Entre la información alfanumérica que tenga una capa, pueden existir atributos que posean un significado estadístico, o que sirvan para generar este tipo de gráficas: valores de población, índices de natalidad, niveles de renta, etc.  

Para representar gráficamente esos datos mediante estadísticas asociadas a los elementos geométricos, a través del estilo M.style.Chart, podemos configurar los siguientes parámetros:  

**Constructor**  

Parámetro | Descripción 
--- | --- |
**type** | {string} - tipo de gráfica: pie, pie3D, donut, bar  
**radius** | {number} - radio de la tarta, o altura máxima de las barras  
**donutRadio** | {number} - radio del interior del donut  
**offsetX** | {number} - desplazamiento en el eje X  
**offsetY** | {number} - desplazamiento en el eje Y  
**stroke** | {object} - borde del gráfico, con color y width.
**fill3DColor** | {string} - color de relleno del cilindro en tartas 3D
**scheme** | {string\|Array<string>\|M.style.chart.schemes} - conjunto de colores que se usa para representar el gráfico. Implementados: classic, dark, pale, pastel, neon, custom. Si el numero de variables es menor que el numero de colores, se cogen los n primeros colores. En caso contrario se repiten colores volviendo a empezar por el primero hasta el último.  
**rotateWithView** | {bool} - Determina si el gráfico rota con el mapa
**variables** | {object\|M.style.chart.Variable\|string\|Array<string>\|Array<M.style.chart.Variable> } - Son las variables que representará la grafica.  

> :bulb: Solo pueden etiquetarse las estadísticas en capas con geometrías no multiparte.


Por ejemplo, supongamos que tenemos una capa de provincias con información sobre el número de habitantes clasificada por rangos de edad, cada rango es un atributo de la capa. En ese caso:  
```javascript
// Definimos une stilo estadistico de tipo tarta
let stylechart = new M.style.Chart({
  // Caracteristicas generales de la grafica
  type: 'pie',
  radius: 25,
  stroke: {color: 'black',width: 1},
  scheme: M.style.chart.schemes.Custom,
  
  // Variables que queremos representar 
  variables: [{
    attribute: '0_15_es',
    legend: '0-15 años',
    fill: '#F2F2F2',
    label: {
      stroke:{color:'white',width: 2},
      radiusIncrement: 10,
      fill: 'black',
      text: '{{0_15_es}}',
      font: 'Comic Sans MS',
    }
  }, {
    attribute: '16_45_es',
    legend: '16-45 años',
    fill: 'blue',
    label: {
      text: function(value, values, feature) {
        return value.toString();
      },
      radiusIncrement: 10,
      stroke: {
        color: '#fff',
        width: 2
      },
      fill: 'blue',
      font: 'Comic Sans MS',
      //scale: 1.25
    }
  }, {
    attribute: '45_65_es',
    legend: '45-65 años',
    fill: 'pink',
    label: {
      text: function(value, values, feature) {
        // return new String(value).toString();
        return value.toString();
      },
      //radiusIncrement: 10,
      stroke: {
        color: '#fff',
        width: 2
      },
      fill: 'red',
      font: 'Comic Sans MS',
      //scale: 1.25
    }
  }, {
    attribute: '65_es',
    legend: '65 años o más',
    fill: 'orange',
    label: {
      text: function(value, values, feature) {
        return value.toString();
      },
      radiusIncrement: 10,
      stroke: {
        color: '#fff',
        width: 2
      },
      fill: '#886A08',
      font: 'Comic Sans MS',
      //scale: 1.25
    }
  }]
});

layer.setStyle(stylechart);
```