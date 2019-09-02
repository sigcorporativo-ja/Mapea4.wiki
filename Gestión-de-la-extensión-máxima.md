> :point_right: <a> Esta entrada está redactada para versiones iguales o superiores a la **v5.0.1** de Mapea </a> :point_left:  

**Qué es la extensión máxima**  

Respecto a un elemento, entenderemos por extensión máxima al _rectángulo fuera del cual no se dibuja información sobre dicho elemento_.  
* Las capas de datos OGC WMS suelen definir su propia extensión máxima a través del tag '_BoundingBox_' de su información de Capacidades.  
* Las capas de datos vectoriales tienen una extensión máxima inherente a los elementos que contengan, y que sería el rectángulo mínimo que los engloba a todos.  
* En un mapa, la extensión máxima sería inicialmente el rectángulo fuera de la cual no se dibujan ninguna de las capas que contiene, aunque esto, como veremos más adelante, puede cambiar según el escenario.  
  
La extensión máxima se define mediante dos coordenadas (x,y), correspondientes a las esquinas inferior izquierda y superior derecha del rectángulo que la representa:
[ x<sub>min</sub>, y<sub>min</sub>, x<sub>max</sub>, y<sub>max</sub> ] 

Mapea gestiona automáticamente las extensiones máximas de las capas y del mapa, de modo que esta última coincida con el menor nivel de zoom por defecto. Pero también ofrece métodos y herramientas para trabajar con ellas y configurarlas, en caso de que se desee otro comportamiento.  

**Cálculo de la extensión máxima**

Veremos a continuación la lógica que se aplica a la hora de calcular la extensión máxima o **maxExtent** de los elementos en Mapea según su tipo, comenzando por los casos más sencillos.

**_> Extensión Máxima de un [WMC](https://github.com/sigcorporativo-ja/Mapea4/wiki/WMC)_**  

1. El especificado en el tag "maxExtent".  

**_> Extensión Máxima de una [capa vectorial](https://github.com/sigcorporativo-ja/Mapea4/wiki/Capas-vectoriales) (WFS, GeoJSON, KML)_**  
1. La menor extensión que englobe a todos sus features.  

Por lo tanto, en las capas vectoriales, getMaxExtent() = getFeaturesExtent().  
> Si se quiere simular un cambio en la extensión máxima de una capa vectorial, y que no se dibujen los features que estén fuera de un bbox determinado, se puede hacer uso de un filtro espacial.
