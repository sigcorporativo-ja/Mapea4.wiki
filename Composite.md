Es posible que una misma capa acepte más de un tipo de simbología a la vez. En esos casos hablamos de **composiciones simbológicas**, y algunos ejemplos de dichas composiciones podrían ser:  
* Una capa puntual con simbología proporcional en base a uno de sus atributos, que además está clusterizada. 
* Una capa categorizada por un atributo, con simbología proporcional en base a otro.  
* Una capa con simbología estadística de tartas, a la que se le aplica simbología proporcional para darle a cada tarta un tamaño diferente en base a un atributo del elemento.

Sin embargo, no todas las combinaciones de estilos son posibles. Así por ejemplo, no tendría sentido aplicar en una misma capa una simbología por Coropleta y otra por Categorización, ya que ambas se pisarían.  

Estas composiciones simbológicas están modeladas en Mapea bajo la clase **M.style.Composite**, de la que heredan todas las simbologías sobre las que pueden añadirse simbologías adicionales:  
* M.style.Proportional
* M.style.Choropleth
* M.style.Category
* M.style.Cluster

Dicha clase posee métodos específicos para la gestión de estilos adicionales: 
* add(M.Style | Array<M.Style>): M.style.Composite
* remove(M.Style | Array<M.Style>): M.style.Composite
* getStyles(): Array<M.Style>

