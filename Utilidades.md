**Diálogos**  
Permite crear diálogos modales de tres tipos: informativos, de error o de éxito de operación:  
```javascript  
M.dialog.info('Mensaje informativo'); // color azul
M.dialog.error('Mensaje de error'); // color rojo
M.dialog.success('Mensaje de éxito'); // color verde
```
Cada tipo de diálogo tiene asociado un color diferente, y se cierran cuando el usuario pincha el botón de aceptar. Además, devuelven un **promise**, para poder controlar el momento en que el usuario lo pinche, si así se desea:  

```javascript  
M.dialog.info('Mensaje informativo').then(function(){
	$(".m-dialog button").first().on("click",function(){
  	alert("botón de diálogo pinchado");
  });
```
