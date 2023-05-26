A continuación se presentan los resultados de la ejecución del Accessibility Scanner:

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/a979e4cc-6f13-4377-8d6c-2136152eb68b)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/7c28e479-2b77-40eb-ab3c-f4c3045c4a8d)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/57760336-74bf-44f5-a9d3-fbaf867aa350)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/0fd59c92-1a6e-4c9f-886c-f6a3da1b6c3d)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/e818f446-f51d-45f1-bd45-b5f9d7e42ee8)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/4553cc7c-751d-445c-9d66-5fef1aa6664c)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/a15194d1-8ec5-4d2e-8dfc-92dc3ca4fb08)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/4208f211-a718-4609-92bf-5577ce290acc)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/dde32296-b670-487f-9db5-4a258cc65911)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/ca99bcda-619d-4089-8cb8-d428eb026b6a)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/ea825d5a-0a84-4f70-9142-133b85f23ff0)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/fcf546e2-1edb-42e9-99a2-2d0a72534612)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/c330db6c-0637-44b5-9dee-b7159c400e42)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/6a2979f0-8ba5-411e-b41f-ea7c5393fdac)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/5670357e-fb26-4764-a0d2-80258530900b)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/1eb7619d-ea20-4064-aa5d-cc4e2b0a05ce)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/7eabd2c9-b433-4292-a84c-3a03414f6a53)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/8ab61416-4fe8-4eb8-a13d-c9e8b6f2238d)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/6dfeed8e-f6cd-41cd-a442-d36b94578dbc)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/62c206f3-8afd-4e83-a2eb-1e09af59fcc0)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/d694045d-4e67-41fb-89e4-adb19bc377b2)

# Revisión de las sugerencias.

El Accessibility Scanner reporta que todas las unidades de tamaño de los textos en el toolbar de la aplicación están definidos con unidades dp y sugiere cambiar estas unidades a sp. Se revisó cada una de las configuraciones de los toolbar de la aplicación para las distintas actividades y se identificó que las unidades de tamaño del texto usadas actualmente son sp por lo que se concluye que el Scanner puede estar interpretando las unidades de altura del toolbar en el diagnóstico y no realmente la medida del texto.

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/335ca8cc-9c18-4ac6-9e18-46f36f80dacc)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/2d1cf375-ea99-4807-85de-ebb66f8fff64)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/1598f24d-be91-4238-9092-90f352caaa19)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/c414cbc0-bf94-46e7-be38-52744ed04df5)


El segundo tipo de sugerencia estaba asociada a la falta de etiquetas que puedan ser interpretadas por Screen Readers. Esta sugerencia fue realizada para las dos listas desplegables disponibles en la actividad de Crear Album. Por lo anterior se agregó el atributo de tipo labelFor para estas dos listas como se muestra a continuación:


![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/8a0954c8-0686-4e87-a3cc-59297b79af98)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/91a42648-4026-4618-9742-2e9c4e16c2c2)

Finalmente, existe una sugerencia asociada a la descripción del icóno de flecha usado por las dos listas desplegables de la vista Crear Album. Teniendo en consideración dicha sugerencia se incluyó el atributo contentDescription en cada uno de estos iconos como se muestra a continuación:

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/780feb4a-4f82-41ca-8420-de4f6f620003)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/691ef6fe-10e1-4f97-91f2-1abcdd11701e)








