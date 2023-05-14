# Micro-Optimizaciones Realizadas 

### 1. Implementación de patrón singleton, correcciones en la formación de las URLs y mejor manejo de errores 

**Patrón Singleton:** La clase ApiService actualmente crea una nueva RequestQueue cada vez que es instanciada. Es una buena práctica seguir el patrón Singleton para este tipo de clase de servicio. De esta manera, sólo se crea una instancia de RequestQueue que se reutiliza en toda la aplicación. Esto puede ahorrar memoria y permitir una gestión centralizada de las peticiones. 

**Construcción de URL:** Es mejor utilizar la clase Uri.Builder para construir URLs. Reduce el riesgo de URLs malformadas y hace el proceso de construcción de URLs más flexible y legible. 

**Gestión de errores:** El ErrorListener de Volley sólo proporciona un VolleyError, pero no indica qué petición ha fallado. Para mejorar la depuración, podemos envolver el error listener en otra función lambda para proporcionar más contexto sobre el error. 

 

### 2. Lint y Refactoring   

Se realizaron cambios sobre el código una vez que se hizo la inspección del código a través de la herramienta que ofrece Android Studio. La inspección del código arrojó warnings sobre archivos que contenían fragmentos de código sin utilizar y archivos incompatibles con la versión de la aplicación. 


![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/596f9556-16be-4798-9cad-3f3503c12230)

Adicionalmente se hizo una inspección de forma manual en todos los archivos del proyecto y se eliminaron imports sin usar, fragmentos de código comentado y funciones que no tenían ningún llamado. El detalle de el refactor se puede consultar en el siguiente link, correspondiente al Pull Request 

https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/pull/48/files 


### 3. Buenas prácticas consumo de memoria 

**Cache Manager **

Con la nueva implementación de la cache manager antes de realizar la petición del NetworkServiceAdapter, comprobamos si los datos ya están disponibles en la caché. Si lo están, los devolvemos inmediatamente. Si no, hacemos la petición de red como siempre, pero también almacenamos la respuesta en la caché antes de devolverla. 

Es importante tener en cuenta que estrategia de almacenamiento en caché sólo almacena datos en memoria, por lo que la caché se borrará cuando se cierre la aplicación o si el sistema decide recuperar memoria. La estrategia aplica para todos los metodos Get actualmente implementados. 