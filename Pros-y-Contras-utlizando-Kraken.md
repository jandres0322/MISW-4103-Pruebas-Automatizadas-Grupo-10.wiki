# Kraken: Pros y Contras

Kraken es una herramienta popular para la automatización de pruebas E2E (end-to-end) que utiliza un enfoque basado en el desarrollo dirigido por comportamiento (BDD) con **Gherkin** y **Cucumber**. Además, emplea patrones de diseño como **Given-When-Then** y **Page Object** para estructurar las pruebas de manera eficiente y mantenible.

## Pros de Kraken

* Una de las ventajas que vimos de utilizar Kraken es que usa Gherkin y Cucumber, esto facilita la creación de pruebas que sean entendibles para todos los miembros del equipo, incluyendo los no técnicos. 

* Kraken permite que los escenarios de prueba se construyan de manera lógica y concisa, facilitando la implementación de casos de uso completos y realistas. Esto es útil para simular la interacción del usuario en flujos de trabajo complejos

* El poder trabajar con dos patrones como Given-When-Then que permite estructurar los pasos de prueba de forma clara, lo cual facilita la lectura y el mantenimiento. Tambien utilizar page Object patrón organiza la lógica de las páginas en objetos reutilizables, haciendo que las pruebas sean más modulares y mantenibles.

* La estructura fácil  de carpetas y la lógica  de donde se deben ejecutar los feactures nos pareció  sencillo , ademas de utilizar archivos de propiedades tipo json facilita el desarrollo. 

* Una super ventaja que no conocíamos es que es de código abierto, Kraken es gratuito y tiene una comunidad que puede aportar soporte y nuevas funcionalidades.

* Al facilitar pruebas en diferentes dispositivos, sistemas operativos y navegadores, Kraken permite organizar las pruebas en suites específicas para cada plataforma.

## Contra de Kraken

* Si vemos necesario tener una curva mas amplia de aprendizaje en Gherkin y adopater un poco mas la mentalidad BDD en todo el equipo.

* Si bien para nuestros escenarios de pruebas no eran muy complejos, creemos que para escenarios complejos puede ser necesarios cambios en algunos elementos específicos de la UI, se puede requerir desarrollos adicionales.

* Al investigar Kraken  es una herramienta relativamente nueva en comparación con otros frameworks de pruebas, Kraken podría tener menos documentación y recursos disponibles para resolver problemas específicos.

* Nos costo un poco con Gherkin definir los escenarios  de pruebas. Ademas en Cucumber, cada paso en un escenario debe estar vinculado a una implementación en código, y se debe crear funciones para cada paso, se puede volver complejo con escenarios mas amplios .