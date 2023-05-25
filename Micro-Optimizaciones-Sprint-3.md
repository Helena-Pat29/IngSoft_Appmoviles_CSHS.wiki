## Micro-Optimizaciones Realizadas

En relación a las micro-optimizaciones realizadas del código de la aplicación y, en vista de que ya se encuentra en su versión final y más estable, se utilizó la herramienta proporcionada por el IDE Android Studio de Inspect Code para analizar y corregir ciertas partes del código, de forma que pueda ser más legible, claro y optimizado.

A continuación, se muestra la imagen resultante antes del proceso de optimización, donde se reflejan los warnings que se pueden corregir:

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/22594624/b37055b4-e7f1-40c0-b188-6f247f759bf2)

Y, a continuación, se muestra la imagen luego de ejecutar el Inspect Code luego de resolver la mayoría de advertencias relacionadas a la optimización de código:

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/22594624/561f5dcb-839a-4b3a-a369-cd86fbe85c80)

Como se puede evidenciar en las imágenes comparativas, se hicieron cambios en:
- Imports que no se estaban usando
- Fragmentos de código que no se estaban usando, bien sean clases, métodos o atributos de clases.
- Corrección en código de lenguaje de Java y Kotlin, tales como lint y usabilidad.
- Implementación en archivos de Strings nombres de la parte visual y de estilos de la app.
- Issues relacionados con la internacionalización del código.
- Fragmentos de código relacionados con el desempeño y la seguridad de la aplicación.
- Solución de bugs y constructores redundantes que relentizan la aplicación.
- Dependencias que no son usadas o no son necesarias.

El Pull Request destinado a realizar estas optimizaciones es: 

- https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/pull/76