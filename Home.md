![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/logo.png)

La Dosis es una aplicación donde hemos tratado de recrear una farmacia online donde el usuario interesado pueda hacer desde una consulta rápida sobre alguna pregunta que tenga hasta comprar los productos más solicitados actualmente con la opción de envío a domicilio.
Primeramente, cuando el usuario se mete en la aplicación le aparecerá un menú principal que consta de 4 opciones: 
1. Registrarse
2. Iniciar sesión
3. Salir de la aplicación
4. Acceder como administrador
![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/Images/menu_principal.png)

Ahora pasaremos a analizar cada opción por separado: 

* _**Registrarse**_ --> Se accede pulsando ‘1’, a continuación se solicita al usuario una serie de datos personales además de un nombre de usuario y una contraseña. Una vez rellenados estos campos se crea la cuenta, donde los datos del usuario se guardan en un fichero, llamado ` usuarios.txt `
![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/Images/registro.png)

Una vez registrado la página le redirige a un submenú de usuario donde tienes varias opciones:
1. Comprar
2. Ver el catálogo
3. Atención personalizada
4. Preguntas frecuentes 
5. Salir

Este submenú lo explicaremos más abajo.

* _**Iniciar sesión**_ --> Se accede pulsando ‘2’, a continuación se pedirá el nombre de usuario que se utilizó al registrarse y su contraseña. Si son correctos ambos se permite entrar al usuario a la aplicación, en caso contrario se pedirá el usuario/contraseña tantas veces como sea necesarias hasta que la introducción de ambas sea correcta.
En este caso para saber si el usuario y la contraseña son correctas usamos un bucle **do while** donde necesitamos el uso de la librería **string.h** ya que utilizaremos _**strcmp**_ para poder ver que el usuario y la contraseña insertada es la correcta.





