*****



### Resumen

Esta es la página "Vista general" de la billetera Qtum, muestra lo siguiente:

Balances

- Disponible
- Pendiente
- Total





![Receive](http://92.222.69.86/images/2.png)



### Transacciones

Esto muestra cualquier transacción que haya ocurrido, tanto las transacciones entrantes como las salientes se muestran, esto incluye monedas que se hayan hecho por staking también.

### Funciones básicas de la billetera

En el lado izquierdo de la billetera, podemos encontrar la funcionalidad básica de billetera como:

- Enviar
- Recibir
- Contrato Inteligente (smart contract)
- Transacciones (Este es un listado histórico de transacciones más detallado y completo.)

### Menu de envio

En el menú de envío, tenemos diferentes funciones, todas son bastante básicas para aprender y usar.

[Recibir](http://92.222.69.86/images/5.png)

![Recibir](http://92.222.69.86/images/6.png)

**Pagar a:**  Aqui ingresaremos la direccion a la que queremos enviar Qtum.**(Solamente funcionaran las direcciones de Qtum ignition).**

**Cantidad: **Aqui ingresamos la cantidad de Qtum que queremos enviar.

Una vez que todos los campos esten llenos, podemos dar click en el boton "Enviar" y las monedas de Qtum seran enviadas a la direccion que ingresamos arriba.



### Recibir



¡Aquí podemos mostrar nuestra dirección de billetera Qtum e incluso generar otras nuevas!

Esto es útil para recibir pagos de más de un remitente y le ayudara a realizar un seguimiento de cada transacción.

![Receive](http://92.222.69.86/images/1.png)







Para obtener la dirección de depósito, simplemente haga clic en "Solicitar pago" y verá un popup con su dirección de depósito de billetera Qtum. Aquí puede recibir monedas de su exchange o de otros usuarios. Para este tutorial, haremos un depósito de prueba de 76 Qtum.



![Receive](http://92.222.69.86/images/4.png)



### Transacciones

Aquí puede ver las transacciones entrantes y salientes, muestra la historia de todas las transacciones, en el pantallazo tenemos una transacción pendiente con algunas confirmaciones.



![Receive](http://92.222.69.86/images/7.png)

![Receive](http://92.222.69.86/images/8.png)

![Receive](http://92.222.69.86/images/9.png)

Ahora tenemos una transacción entrante con 6 confirmaciones en blockchain. Para que estos tokens comiencen a hacer staking, necesitamos un mínimo de 500 confirmaciones. Además, siempre deje su billetera abierta y desbloqueada para hacer staking.



### Cifrar Billetera

Primero, vamos a encriptar esta billetera antes de realizar la copia de seguridad, esto también permitirá encriptar la copia de seguridad. Ve a la configuración -> Cifrar billetera.   

![Receive](http://92.222.69.86/images/10.png)

A continuación, ingrese la contraseña de esta billetera, **por favor recuerde esta contraseña porque sin ella perderá acceso a su Qtum.**



![Receive](http://92.222.69.86/images/11.png)

Después de ingresar y aceptar la contraseña, la billetera se reiniciará y se encriptara.



### Copias de Seguridad



![Receive](http://92.222.69.86/images/12.png)



Para acceder a la opción de copia de seguridad, ingresamos a File / Backup Wallet y luego ingresamos la ruta y el nombre.

![Receive](http://92.222.69.86/images/13.png)



Después de ingresar el nombre de la copia de seguridad y hemos verificado la ruta en la que se guarda la billetera, podemos hacer clic en Guardar. Ahora hemos respaldado exitosamente nuestra billetera.



### Restore wallet backup

Actualmente no hay ninguna opción para restaurar una copia de seguridad de la interfaz de usuario, debemos hacerlo manualmente. Por favor cierre la billetera antes de hacer esto. 

**En Windows: **

​	Vaya a %appdata%/Qtum y copie wallet.dat a esa carpeta, aquí tenemos unos  screenshots mostrando el proceso ***(suponemos que la cartera ya está respaldada en la carpeta Documentos)*:**





![Receive](http://92.222.69.86/images/15.png)



Primero, hacemos clic en la herramienta de búsqueda en Windows y luego escribimos% appdata%, hacemos clic en la carpeta que aparece y esto abrirá lo siguiente

![Receive](http://92.222.69.86/images/16.png)

A continuación, abrimos la carpeta Qtum y copiamos nuestra copia de seguridad, que en este ejemplo se encuentra en Documentos, nos preguntará si queremos reemplazar el archivo, por lo que hacemos clic en aceptar. ![Receive](http://92.222.69.86/images/17.png)



### En Mac:

​	Vaya a ~/Library/Application\ Support/Qtum/ y copie wallet.dat a esa carpeta, aqua hay algunos screenshots mostrando el proceso ***(Asumimos que la billetera ya está respaldada en la carpeta Documentos)*:**



![Receive](http://92.222.69.86/images/18.png)

![Receive](http://92.222.69.86/images/19.png)

![Receive](http://92.222.69.86/images/20.png)

Ahora simplemente copiamos la copia de seguridad wallet.dat en esta carpeta y luego reiniciamos la billetera Qtum, hemos restaurado con éxito desde la copia de seguridad.

### En Linux:

​	Vaya a ~/.qtum/ y copie wallet.dat y copie wallet.dat a esa carpeta.



![Receive](http://92.222.69.86/images/21.png)



Este screenshot se lleva a cabo en Lubuntu, el proceso cambiará dependiendo de la interfaz de usuario / escritorio que esté usando, sin embargo, la ruta será la misma: ~/.qtum/ 



### Staking 

Para que tenga lugar staking, debemos: 

1. Tener una transacción con más de 500 confirmaciones en blockchain
2. Desbloquee nuestra billetera antes de hacer staking (preferiblemente antes de llegar a 500 confirmaciones en sus entradas).
3. Mantenga nuestra billetera abierta en todo momento, de lo contrario, incluso si nuestras moneda están ya madura, no podrán hacer staking.

A continuación, se explica cómo desbloquear la billetera solo para hacer staking.



![Receive](http://92.222.69.86/images/22.png)



**Recuerde tener su billetera abierta 24/7, si la cierra, no podrá hacer staking**

![Receive](http://92.222.69.86/images/23.png)

**Por favor asegúrese de que “for staking only" esté seleccionado.**
