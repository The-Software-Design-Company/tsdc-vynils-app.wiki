### Micro-Optimizaciones performance

Durante el sprint se realizaron micro-optimizaciones frente a los siguientes tipos de warnings:
* Node can be replaced by a TextView with compound drawables
* Absolute layout params
* Redundant namespace
* Unnecessary parent layout
* Unused resources

Antes de realizar las micro-optimizaciones teníamos:

![image](https://github.com/The-Software-Design-Company/tsdc-vynils-app/assets/48004607/90d3c50d-5e85-4173-87a8-8cb7dbdc3ff8)


Luego de las micro-optimizaciones obtuvimos:

![image](https://github.com/The-Software-Design-Company/tsdc-vynils-app/assets/48004607/30311368-c1fa-46b3-9c3a-457db60fd41e)

* Respecto de Invalidating all recycler view data: no realizamos ajustes debido a que el Lint sugiere no notificar todos los eventos si bien tiene lógica, nuestro propósito es que si cambia el conjunto de datos precisamente se notifique.
* Respecto de Node can be replaced by TextView with compound drawables: lo sugerido por el lint no tiene sentido sobre el layout que se construyó.
* Overdraw: Painting regions more than once:  si bien tiene lógica si se quitan ejemplo los colores explícitos, si se suprimen no se logra el color esperado del layout.
* Unnecessary parent layout: se ajustó las que si era correcto suprimir el padre, ejemplo frames que contenían scrollview, pero en otros casos no aplicaba quitar los padres.
