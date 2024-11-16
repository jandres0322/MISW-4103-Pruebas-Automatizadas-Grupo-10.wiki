# Pro y Contra Herramientas para Regresión Visual **ResembleJS**

**ResembleJS **es una biblioteca de código abierto en JavaScript utilizada en nuestro proyecto para realizar pruebas de regresión visual entre las versiones 4.5 y 5.96 de la plataforma GHOST. La herramienta nos permitió comparar imágenes de referencia de la interfaz de usuario (UI) en ambas versiones, identificando cambios visuales no deseados. ResembleJS genera imágenes de diferencia que resaltan las áreas modificadas, ayudando a evaluar los efectos de las actualizaciones en el diseño y funcionamiento de la UI. 

## Pros de ResembleJS 
* Ser gratuito permitió usarlo sin incurrir en costos adicionales, ideal para el alcance del proyecto.
* Detectó diferencias entre las interfaces de las versiones 4.5 y 5.96, resaltando áreas afectadas por cambios de diseño.
* Al ser JavaScript un lenguaje conocido, la curva de aprendizaje para trabajar con ResembleJS es baja, especialmente para el equipo que a trabajado en desarrollos web.
* Generar una imagen de diferencia, las áreas de la pantalla que han cambiado entre dos versiones de la interfaz se resaltan visualmente.
* El reporte HTML presenta las diferencias de manera visual, utilizando colores y marcas en las áreas modificadas, lo que facilita la identificación de los cambios en la interfaz gráfica de la aplicación.

## Contra de Kraken

* Aunque es útil para pruebas visuales, ResembleJS no detecta errores lógicos o funcionales, por lo que el reporte no puede ser usado como la única fuente de validación en una prueba.
* ResembleJS no tiene capacidad para interpretar el contexto funcional o semántico de las diferencias, lo que significa que el equipo debe decidir si los cambios son importantes o no.
* El reporte muestra áreas modificadas, pero no ofrece un análisis profundo de las causas o razones detrás de los cambios visuales, lo que puede ser un inconveniente en pruebas más detalladas.