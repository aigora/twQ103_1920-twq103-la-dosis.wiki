![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/logo.png)
![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/diagrama_de_flujo.png)

La Dosis es una aplicación donde hemos tratado de recrear una farmacia online donde el usuario interesado pueda hacer desde una consulta rápida sobre alguna pregunta que tenga hasta comprar los productos más solicitados actualmente con la opción de envío a domicilio.
Primeramente, cuando el usuario se mete en la aplicación le aparecerá un menú principal que consta de 4 opciones: 
1. Registrarse
2. Iniciar sesión
3. Salir de la aplicación
4. Acceder como administrador
![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/Images/menu_principal.png)

Ahora pasaremos a analizar cada opción por separado: 

## Registrase    
Se accede pulsando ‘1’, a continuación se solicita al usuario una serie de datos personales además de un nombre de usuario y una contraseña. Una vez rellenados estos campos se crea la cuenta, donde los datos del usuario se guardan en un fichero, llamado ` usuarios.txt `
![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/Images/registro.png)

Una vez registrado la página le redirige a un submenú de usuario donde tienes varias opciones:
1. Comprar
2. Ver el catálogo
3. Atención personalizada
4. Preguntas frecuentes 
5. Salir

Este submenú lo explicaremos más abajo.

## Iniciar sesión 
Se accede pulsando ‘2’, a continuación se pedirá el nombre de usuario que se utilizó al registrarse y su contraseña. Si son correctos ambos se permite entrar al usuario a la aplicación, en caso contrario se pedirá el usuario/contraseña tantas veces como sea necesarias hasta que la introducción de ambas sea correcta.

**CÓDIGO UTILIZADO**:En este caso para saber si el usuario y la contraseña son correctas usamos un bucle **do while** donde necesitamos el uso de la librería **string.h** ya que utilizaremos _**strcmp**_ para poder ver que el usuario y la contraseña insertada es la correcta.
![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/Images/codigo_usuario.png)
![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/Images/inicio_sesion.png)

Una vez que la sesión se inicia correctamente nos vuelve a dirigir al submenú de usuario.

## Salir de la aplicación
 Se accede pulsando ‘3’, en este caso se abrirá un submenú pidiendo confirmación de si desea realmente salir de la aplicación; en caso afirmativo el usuario deberá pulsar 1 y su sesión se cerrará y en caso contrario deberá pulsar 2 en este caso se le redirigirá al menú principal.

**CODIGO UTILIZADO**:En esta parte del programa utilizamos un bucle **do while** para pedir al usuario la opción SI o NO esto se repetirá si el usuario teclea cualquier otro número que no sea ni el 1 ni el 2; después usamos un bucle **if-else** para saber si realmente desea salir en caso de pulsar 1 imprimirá un mensaje donde se muestre  `Sesión cerrada con exito, hasta pronto ` , en caso de marcar 2 se le redirige al menú principal.

![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/Images/codigo_salir.png)
![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/Images/salir.png)

## Administración
Se accede pulsando ‘4’ si eres administrador podrás acceder a toda la información almacenada anteriormente en un fichero de las becas solicitadas mediante un usuario y una contraseña (_admin, 7891_).

![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/Images/codigo_admin.png)

**CODIGO UTILIZADO**:Definimos al principio del programa dicho usuario y contraseña para después hacer una comparación y comprobar si son correctos (**strcmp**). El programa lee el fichero mediante un **fread**, comprobando previamente que el fichero se abre con normalidad.
![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/Images/informacion.png)

Ahora pasamos a analizar el menú de usuario que como hemos dicho anteriormente tienes 4 opciones.
1. Comprar
2. Ver el catálogo
3. Atención personalizada
4. Preguntas frecuentes 
5. Salir

![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/Images/menu_usario.png)

## Compra
En este caso usuario debe pulsar 1, a continuación el programa le hace 2 preguntas, una primera si es familia numerosa y si es mayor de 65, en caso de escoger alguna de las 2 opciones el cliente obtendrá un 30 % de descuento en su compra. Una vez que se responden estas preguntas saldrá el catálogo con los precios de cada producto este proceso lo hemos realizado con una función llamada compra donde nos muestra el catalogo y nos permite ir seleccionando todos los productos que queramos comprar hasta pulsar la tecla 13 que es la de finalizar compra, cuando se pulsa 13 le aparecerá el precio final de todos los productos que haya seleccionado.
![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/Images/descuentos.png)
![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/Images/compra.png)



**CÓDIGO UTILIZADO**: hemos utilizado un do while para poder hacer una suma iterativa. En la función cupones hemos utilizado condicionales y dentro de ellos un do while para la opción de que te lo envíen a domicilio. Luego hemos utilizado un strcmp para comprobar si el cupón (_dosis_) que ha introducido el usuario es correcto y así se le aplique el descuento.
![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/Images/codigo_compra.png)

![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/Images/cupones1.png)
![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/Images/cupones2.png)


## Catalogo
En esta opción el usuario tiene la posibilidad de ver los productos con sus respectos precios. Para ello hemos usado un fichero llamado  ` catalogo.txt  `.
![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/Images/catalogo2.png)

## Atencion personalizada
En esta opción, el usuario dispondrá de información de la empresa para poder contactar con nosotros de manera mas efectiva.El código utilizado es el siguiente: 
 ```
 printf("Adjuntamos nuestros datos de contacto\n");
	 	
	 	 printf("Puedes encontrarnos en: \nC/Lagartera 32 \nC/Plaza Elipa 12 \nAvenida de America\n"); 
		 printf("Nuestro numero de tlf es: 916547890\n");
		 printf("Y dejamos tambien nuestro correo para mas ayuda ladosistufarmaciaonline@hotmail.com\n ");    
 ```
## Preguntas frecuentes
Si pulsas 4, tienes la posibilidad de ver las preguntas mas frecuentes.Para mostrar las preguntas más frecuentes realizadas por otros usuarios las hemos recogido en un fichero llamado  ` preguntas.txt `.
![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/Images/preguntas_frecuentes.png)

## Salir del programa
Si pulsas 5, en este caso el programa te preguntara si quieres salir de la aplicacion;en caso afirmativo el usuario deberá pulsar 1 y su sesión se cerrará y en caso contrario deberá pulsar 2 en este caso se le redirigirá al menú de usuario.
![](https://github.com/aigora/twQ103_1920-twq103-la-dosis/blob/master/Images/salir.png)