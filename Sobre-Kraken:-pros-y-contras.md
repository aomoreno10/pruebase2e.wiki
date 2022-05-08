# Kraken
## Pros
- Consolidación de pasos de ejecución de cada prueba en un documento .feature usando lenguaje natural, creando así a la vez documentación de la aplicación.
- Es una aplicación 'open source' de automatización de pruebas E2E agnóstica respecto al software a testear, pudiendo ser utilizada para probar tanto aplicaciones web como móviles.
- Generación automática de reportes de ejecución de cada prueba.
- Ejecución de múltiples instrucciones en paralelo e interacciones entre dichos hilos, logrando simular escenarios donde se involucran dos o mas usuarios.
- Posibilidad de creación de datos de prueba aleatorios.
## Contras
- La definición y organización de numerosos pasos es insostenible, puesto que todos deben ser contenidos en un único archivo step.js.
- Imposibilidad de ejecutar múltiples archivos .feature en OS Windows.
- Documentación imprecisa respecto al ajuste de la herramienta por primera vez, ya que, a pesar de que en su apartado de prerrequisitos se nombra Android SDK y Java, estos no son necesarios para hacer testeo de aplicaciones web.
- Inexistencia de documentación de mensajes de error retornados por la aplicación y sus posibles soluciones.
- A pesar de ser una aplicación 'open source', no cumple con los estándares de la comunidad de GitHub para proyectos [open source](https://opensource.guide/). Ver la pestaña 'Insights' del repositorio en su apartado 'Community Standards'. 
- El repositorio no cuenta con una política de seguridad. Ver pestaña 'Security'. 