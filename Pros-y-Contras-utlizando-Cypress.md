# Cypress: Pros y Contras

Cypress es una herramienta de automatización de pruebas de extremo a extremo que utiliza JavaScript como lenguaje base y permite escribir pruebas directas para aplicaciones web. Está diseñada para ejecutarse en el navegador.

## Pros de Cypress

* Cypress posee una facil configuración. No requiere configuraciones complejas y se puede instalar facilmente con los instaladores de dependencias como npm o yarn, la configuración de ejecución es tan sencilla como agregar un script en el package.json.

* Cypress tiene una depuración eficientes de las pruebas que se escriben esto permite visualizar lo que sucede mientras las pruebas se ejecutan. Además, brinda la herramienta "Cypress Dashboard" que facilita la depuración mostrando capturas de pantalla, pasos y detalles precisos.

* Cypress automaticamente cuenta con tiempos de espera, esto permite que los elementos de la página  estén disponibles antes de realizar una acción. Esto reduce significativamente la necesidad de agregar esperas.

* Cypress se ejecuta directamente en el navegador, permite una rápida interacción entre las pruebas y la aplicación bajo pruebas.

* Cypress al realizar la ejecución en el navegador tiene acceso completo al DOM, por lo que facilita la interacción directa con la aplicación web.

## Contras de Cypress

* Cypress solo permite escribir pruebas en JavaScript. Esto se puede considerar una limitante para los equipos que utilicen otros lenguajes de programación

* Cypress soporta Chrome, Firefox, Edge y otros navegadores, pero durante el desarrollo solo se puede ejecutar en un navegador al mismo tiempo.

* Cypress no maneja bien las pruebas que impliquen múltiples pestañas o dominios diferentes.

* Cypress se ejecuta en el navegador y requiere acceso directo al DOM por lo cual consume una cantidad considerable de recursos. Esto puede ser un problema en ambientes de pruebas con limitación de recursos.

* 