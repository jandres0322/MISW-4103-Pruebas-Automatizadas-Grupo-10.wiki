# Pro y Contra Herramientas para Regresión Visual **BackstopJS**

**BackstopJS** es una herramienta de código abierto utilizada en nuestro proyecto para realizar pruebas de regresión visual entre las versiones 4.5 y 5.96 de la plataforma GHOST. La herramienta nos permitió capturar automáticamente capturas de pantalla de diferentes vistas y resoluciones de la interfaz de usuario (UI) y compararlas entre las versiones. BackstopJS genera reportes visuales detallados que destacan los cambios entre las imágenes de referencia y las actuales, ayudando al equipo a identificar diferencias significativas en el diseño y la apariencia de la UI.

## Pros de BackstopJS
* **Gratuito y de código abierto**: Permitió utilizarlo sin incurrir en costos adicionales, alineándose con el presupuesto del proyecto.
* **Automatización de capturas de pantalla**: Simplifica las pruebas para interfaces responsivas al capturar automáticamente vistas en diferentes resoluciones y puntos de ruptura.
* **Reportes visuales claros**: Ofrece reportes HTML que muestran las diferencias con colores y áreas resaltadas, facilitando la interpretación de los cambios.
* **Consistencia y repetibilidad**: Integra herramientas como Puppeteer, Cypress o Playwright para realizar capturas desde navegadores controlados por código, garantizando resultados uniformes.
* **Soporte para configuraciones avanzadas**: Permite definir tiempos de espera para cargas o interacciones previas a las capturas, útil para aplicaciones con contenido dinámico.

## Contra de BackstopJS
* **Limitación en detección de errores funcionales**: No identifica errores lógicos o funcionales, por lo que no puede ser utilizado como única herramienta de validación.
* **Curva de aprendizaje inicial**: Su configuración puede ser compleja para usuarios sin experiencia previa en herramientas de pruebas visuales.
* **Requiere recursos adicionales**: Demanda más tiempo de ejecución y potencia de procesamiento, especialmente al probar múltiples vistas y resoluciones.
* **Dependencia de navegadores específicos**: Utiliza navegadores controlados por Puppeteer, Cypress o Playwright, limitando las pruebas en otros navegadores no soportados.
* **Integración más compleja**: Su incorporación al flujo del proyecto puede aumentar el tiempo de configuración en pipelines de CI/CD, especialmente para escenarios avanzados.

---
