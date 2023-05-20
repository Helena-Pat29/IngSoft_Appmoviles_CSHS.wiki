## Ejecución de la prueba

### Obtener el APK a probar

Para generar el APK, en Android Studio, en el menú de la parte superior seleccione la opción Build > Build Bundle(s)/APK(s) > Build APK(s). Al finalizar el proceso se podrá ver un mensaje el cual indica que se generó el APK deseado y permite localizar el archivo en el sistema de archivos. La alerta se ve de la siguiente forma:

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/83895c63-1614-4871-ac9e-32150f472d6c)

### Ejecutar la Prueba Monkey

Se conecta un dispositivo Android a la computadora asegurándose que esté conectado en modo de transferencia de archivos y tenga activadas las opciones de desarrollador. Se verifique que el dispositivo ha sido reconocido y que se estableció un puente ADB ejecutando el siguiente comando en una terminal:

adb devices

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/50c23d99-0f9e-4478-a78f-0b689fcbb000)

Para ejecutar pruebas de Monkey, primero es necesario que el APK esté instalado en el dispositivo Android y sea reconocido por el Packet Manager. Para esto, desde la misma terminal se ubica el archivo APK que generó en el primer paso, y ejecute el siguiente comando para instalarlo en el dispositivo:

adb install app-debug.apk

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/aa19947e-b6a1-41bc-b381-3af127334614)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/f5ab0621-7bda-4258-84a0-b36ab3182160)

Luego de haberlo instalado, se ejecuta el siguiente comando para iniciar la prueba con 100 eventos igualmente distribuidos:

adb shell monkey -p com.example.vynils -v 100

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/17ed4e33-be7a-4f45-8201-61d8aae5b4f4)

## Resultados 

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/d0f04a5a-f397-4318-908f-34cda149ef98)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/a4b1f476-789b-4a10-ae74-59350393be60)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/b5690f6a-b761-4d3b-b405-821ce86d497e)

## Conclusiones