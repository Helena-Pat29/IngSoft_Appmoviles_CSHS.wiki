# Buenas prácticas para el consumo de memoria, prevenir ANRs y mejorar accesibilidad

## Cache Manager 

Con la nueva implementación de la cache manager antes de realizar la petición del NetworkServiceAdapter, comprobamos si los datos ya están disponibles en la caché. Si lo están, los devolvemos inmediatamente. Si no, hacemos la petición de red como siempre, pero también almacenamos la respuesta en la caché antes de devolverla. 

Es importante tener en cuenta que estrategia de almacenamiento en caché sólo almacena datos en memoria, por lo que la caché se borrará cuando se cierre la aplicación o si el sistema decide recuperar memoria. La estrategia aplica para todos los metodos Get actualmente implementados. 

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/9d659878-1783-4e57-ac68-5790059091b2)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/e458ad36-1f55-475b-9ad3-1064f9a28059)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/d1e8c154-36f7-4073-a929-c023d5297ffb)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/569069f2-ce6b-465c-8098-cc52ed93d672)

