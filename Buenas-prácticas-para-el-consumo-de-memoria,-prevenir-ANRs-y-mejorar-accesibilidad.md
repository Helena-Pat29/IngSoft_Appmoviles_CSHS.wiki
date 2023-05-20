# Buenas prácticas para el consumo de memoria, prevenir ANRs y mejorar accesibilidad

## Cache Manager 

Con la nueva implementación de la cache manager antes de realizar la petición del NetworkServiceAdapter, comprobamos si los datos ya están disponibles en la caché. Si lo están, los devolvemos inmediatamente. Si no, hacemos la petición de red como siempre, pero también almacenamos la respuesta en la caché antes de devolverla. 

Es importante tener en cuenta que estrategia de almacenamiento en caché sólo almacena datos en memoria, por lo que la caché se borrará cuando se cierre la aplicación o si el sistema decide recuperar memoria. La estrategia aplica para todos los metodos Get actualmente implementados. 

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/9d659878-1783-4e57-ac68-5790059091b2)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/e458ad36-1f55-475b-9ad3-1064f9a28059)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/d1e8c154-36f7-4073-a929-c023d5297ffb)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/569069f2-ce6b-465c-8098-cc52ed93d672)

## Implementación de Corrutinas para prevenir ANRs

De acuerdo con la estrategia formulada por el equipo se determinó que la implementación de corrutinas se realizaría en en las tareas encargadas de consumo de datos del API. A continuación, se presentan algunos fragmentos de código donde se evidencia esta implementación. 

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/097b3116-88fc-4d9d-9b7f-6f811ec55872)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/fcbb1745-b607-4b97-a35d-11a3ea30ea38)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/e422ef4f-6cd8-4af5-8fa9-6a00f47c9694)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/af0d8276-2211-471d-bb15-ea5e625b3d98)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/e95556f1-77ba-458f-afd1-04a7ae8df547)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/c2f8761f-0abf-497d-86f5-4754e4093bbe)


## Mejoras a Accesibilidad

[Reporte Accesibilidad, Análisis y Correcciones](Reporte-del-Análisis-de-Accesibilidad-de-la-Aplicación)
