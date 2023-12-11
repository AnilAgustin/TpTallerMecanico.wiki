# Test en Desarrollado de Software

En el contexto del desarrollo de software, un "test" (prueba) se refiere a un conjunto de acciones diseñadas para evaluar el comportamiento de un componente, módulo o sistema en particular. Los tests son esenciales para garantizar que el software funcione según lo previsto y para detectar posibles errores o fallos.

Existen diferentes tipos de tests, incluyendo pruebas unitarias, pruebas de integración, pruebas de sistema, entre otras. Las pruebas unitarias se centran en verificar el correcto funcionamiento de unidades individuales de código, mientras que las pruebas de integración evalúan la interacción entre varios componentes. Las pruebas de sistema abordan la funcionalidad global del sistema.

JUnit 5:
Es un marco de prueba unitaria para el lenguaje de programación Java. Proporciona anotaciones y clases para escribir y organizar pruebas unitarias de manera efectiva. Es una herramienta esencial para el desarrollo en Java, facilitando la creación y ejecución de tests de manera efectiva.
JUnit 5 es la versión más reciente de este marco y trae consigo varias mejoras con respecto a versiones anteriores.

***
### Test Realizados en el proyecto 
![Test Realizados](https://github.com/AnilAgustin/TpTallerMecanico/assets/73183262/3b134ed3-f0c1-4c4d-9244-ae876a08c555)

***
#### Test calcularSubTotal
Ejemplo de uno de los test realizados que comprueba que el método calcularSubtotal(); realice el calculo correctamente

![Test Subtotal](https://github.com/AnilAgustin/TpTallerMecanico/assets/73183262/c6514ca9-37d4-41f7-a95e-3616c2e68dc2)

***
### Explicación de algunos de los test realizados

Test de Cantidad Vacío y Límite: Este test verifica la integridad del campo al asegurarse de que no esté vacío y que no supere el límite establecido de 300 caracteres.

Test de Total sin Impuesto:
Este test compara el valor total sin impuesto con la suma de los subtotales pertenecientes a la orden. Ambos valores deberían ser idénticos como parte de la verificación de la coherencia de los cálculos.

Test Técnico:
El test técnico se encarga de validar la entrada de datos en un campo específico, asegurándose de que no contenga números y que no esté vacío. La integridad del campo se evalúa en función de estas condiciones, garantizando la calidad y consistencia de la información ingresada. Ademas, se testea si un objeto Tecnico realmente se almacena en la base de datos o no.
