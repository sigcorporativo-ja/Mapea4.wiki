> :point_right: <a> Esta entrada está redactada para versiones iguales o superiores a la **v5.0.1** de Mapea </a> :point_left:  

**Qué es la extensión máxima**  

Respecto a un elemento, entenderemos por extensión máxima al _área o a la vista fuera de la cual no se dibuja información sobre dicho elemento_.  
* Las capas de datos OGC WMS suelen definir su propia extensión máxima a través del tag '_BoundingBox_' de su información de Capacidades.  
* Las capas de datos vectoriales tienen una extensión máxima inherente a los elementos que contengan, y que sería el área mínima que los engloba a todos.  
* En un mapa, la extensión máxima sería inicialmente la zona fuera de la cual no se dibujan ninguna de las capas que contiene, aunque esto, como veremos más adelante, puede cambiar según el escenario.  
  
La extensión máxima se define mediante dos coordenadas (x,y), correspondientes a las esquinas inferior izquierda y superior derecha del rectángulo o cuadrado que la representa:
[ x<sub>min</sub>, y<sub>min</sub>, x<sub>max</sub>, y<sub>max</sub> ] 

Mapea gestiona automáticamente las extensiones máximas del mapa y de las capas, pero también ofrece métodos y herramientas para trabajar con ellas y configurarlas.  