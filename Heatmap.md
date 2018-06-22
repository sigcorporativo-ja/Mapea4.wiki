Los **mapas de calor** o **heatmaps** son mapas que muestran _la intensidad relativa de los elementos de una capa de puntos_. El valor que dará peso a la intensidad viene definido por un **atributo** de dichos elementos, y el color o la representación de esa escala de intensidad vendrá dada por una rampa de colores o **gradiente** determinada.  

Ejemplo:  

Parámetros

Parámetro | Descripción 
--- | --- |
**atributo** | {string} - atributo o función que establece el peso en la intensidad
**gradiente** | Array\<string\> - los colores que definen el gradiente de intensidad
**blur** | {number} - tamaño de la borrosidad en pixeles
**radius** | {number} - radio de influencia del punto en pixeles
**opacity** | {number} - nivel de opacidad