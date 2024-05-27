### Video de ejecucion de Monkey en dispositivo Fisico APK Sprint 2 - 5 HU.
[Link al video, nivel de acceso Cuenta Uniandes](https://uniandes-my.sharepoint.com/:v:/g/personal/cc_delgado_uniandes_edu_co/EW2EUYbhKU5PgH0VasYLPPEBAelAq1D0tvyuuIWtQnPvvA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=gXiYWy).

### Video de ejecución de Monkey en dispositivo Fisico Apk Sprint 3 - 8 HU.
[Link al video, nivel de acceso Cuenta Uniandes](https://uniandes-my.sharepoint.com/:v:/g/personal/cc_delgado_uniandes_edu_co/EUTUvFcitVpFtR8fBz39F30BcKnGbs0j63eL84XDM6Jeqg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=695Bw1)

## Ejecución de Application Exerciser Monkey 

### Entorno de Prueba utilizado:
- Computadora: Windows 11 Home, Versión 23H2 (OS Build 22631.3447)
- Dispositivo: Samsung Note 20 Ultra con Android 13, Versión de One UI 5.1, conectado por USB.

### Prerequisitos:
- Tener instalado el SDK de Android.  
- Tener un dispositivo Android físico o un emulador que permita hacer depuración por USB.
- Tener la aplicación Android a probar instalada en el equipo o emulador.

### Pasos para la ejecución:
1. Abre el símbolo del sistema o PowerShell en Windows, o la Terminal en macOS y Linux.
2. Navega a la carpeta `platform-tools` dentro del SDK de Android. La ruta común en Windows es `C:\Users\<user>\AppData\Local\Android\Sdk\platform-tools>`.
3. Conecta tu dispositivo físico por USB y asegúrate de tener habilitada la depuración por USB.
4. Ejecuta el comando `adb devices` para listar los dispositivos conectados y confirmar que el dispositivo aparezca como `device`. 
![Paso 4](https://github.com/jfcopete/MISW4203-Rabbits-Mobile/assets/142282285/969d7d68-d17f-4f12-90c0-cb260cc69b6c)
5. Ejecuta el comando:
    ```bash
    adb -s R58RB3496BZ shell monkey -p com.example.vinilos_rabbits -v 500
    ```
    Reemplaza `R58RB3496BZ` por el ID de tu dispositivo/emulador y `com.example.vinilos_rabbits` por el nombre del paquete de la aplicación bajo prueba.
    Este comando ejecuta el Monkey corriendo 500 eventos aleatorios en la aplicación `Vinilos Rabbits`. 
![Paso 5](https://github.com/jfcopete/MISW4203-Rabbits-Mobile/assets/142282285/bc201107-a20e-4505-b7b4-1b32290d4615)

### Más Información:
Puedes encontrar la lista de flags para configurar el Monkey de forma completa en la [documentación oficial de Android Monkey](https://developer.android.com/studio/test/other-testing-tools/monkey).
