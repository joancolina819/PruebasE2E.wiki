
## Kraken
 
| Pros | Contras | 
|--------|---------|
| El lenguaje que se utiliza para desarrollar las pruebas es fácil de entender para desarrolladores y personas del negocio| En el sistema operativo windows aún cuando todos los prerrequisitos estaban instalados costo tiempo y troubleshooting para que kraken los reconociera |
| Es flexible en cuanto a los niveles de detalle que le permite al desarrollador probar en cada escenario | La librería de Cucumber no cuenta con documentación extensa para poder aprender como utilizar a detalle la herramienta. |
| La curva de aprendizaje para realizar las pruebas en kraken fue corta |  Puede llegar a tomar bastante tiempo en ejecución dado la complejidad de las pruebas.|  
| Es multiplataforma, por lo que permite ejecutar pruebas en aplicaciones web y dispositivos móviles. | No permite correr un archivo .feature en particular por lo que en cada escenario toco ejecutar los escenarios siempre en el archivo my_fisrt.feature |  

## Cypress

| Pros | Contras | 
|--------|---------|
| Es facil identificar los elementos que se quieres interactuar y programar la forma de como interactuar con estos elementos, ejempo los tipo input. | No hay soporte en las versiones actuales de cypress para utilizar el paquete de `cypress-cucumber-preprocessor` que permitia integrar las pruebas con lenguaje natural cumcumber.  | 
| La ejecucion de las pruebas es facil, cuenta con una interfaz y dashboard donde visualizar de mejor manera los issues y errores generados. |  Es fácil de que las pruebas bloqueen el programa al iniciar sesión debido a que se identifica el intento de varias veces de iniciar sesión. |
| No es requerido especificar constantemente los tiempos que cypress debe esperar para que se carge un elemento.| Se debe ejecutar muchas veces una misma prueba debido a que muchas veces termina en otra parte diferente a la ruta especificada. |
