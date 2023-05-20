Ejecución de la prueba

Se conecta un dispositivo Android a la computadora asegurándose que esté conectado en modo de transferencia de archivos y tenga activadas las opciones de desarrollador. Se verifique que el dispositivo ha sido reconocido y que se estableció un puente ADB ejecutando el siguiente comando en una terminal:

adb devices

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/50c23d99-0f9e-4478-a78f-0b689fcbb000)

Para ejecutar pruebas de Monkey, primero es necesario que el APK esté instalado en el dispositivo Android y sea reconocido por el Packet Manager. Para esto, desde la misma terminal ubique el archivo APK que generó en el primer paso, y ejecute el siguiente comando para instalarlo en el dispositivo:

adb install app-debug.apk

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/aa19947e-b6a1-41bc-b381-3af127334614)

![image](https://github.com/Helena-Pat29/IngSoft_Appmoviles_CSHS/assets/111322573/f5ab0621-7bda-4258-84a0-b36ab3182160)


