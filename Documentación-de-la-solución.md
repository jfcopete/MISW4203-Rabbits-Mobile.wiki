## Arquitectura de componentes general
### Capa UI
La función de la IU es mostrar los datos de la aplicación en la pantalla y servir como punto principal de interacción con el usuario. Cuando los datos cambian, ya sea debido a la interacción del usuario (como cuando presiona un botón) o una entrada externa (como una respuesta de red), la IU debe actualizarse para reflejar los cambios. En efecto, la IU es una representación visual del estado de la aplicación tal como se recuperó de la capa de datos.

### Capa Dominio
La capa de dominio es responsable de encapsular la lógica empresarial compleja o la lógica empresarial simple que varios ViewModels reutilizan. Esta capa es opcional porque no todas las apps tendrán estos requisitos. Solo debes usarla cuando sea necesario; por ejemplo, para administrar la complejidad o favorecer la reutilización.

### Capa De Datos
Si bien la capa de IU contiene estados relacionados y lógica de la IU, la capa de datos contiene datos de la aplicación y lógica empresarial. La lógica empresarial es la que aporta valor a la app: está compuesta por reglas empresariales reales que determinan cómo se deben crear, almacenar y cambiar los datos de la aplicación.

![image](https://github.com/jfcopete/MISW4203-Rabbits-Mobile/assets/29156285/f59fe54d-05f6-4229-bbc6-42dc8191336f)

Reference:

https://developer.android.com/topic/architecture/ui-layer?hl=es-419
https://developer.android.com/topic/architecture/domain-layer?hl=es-419
https://developer.android.com/topic/architecture/data-layer?hl=es-419