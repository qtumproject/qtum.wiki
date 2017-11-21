Muchos usuarios prefieren usar un VPS con fines de staking, es más seguro que usar su máquina local y es más conveniente para la mayoría de las personas, ya que no necesita dejar su computadora encendida las 24 horas, también hay algunas soluciones muy económicas y estables que puedes usar. 

En este tutorial mostraremos cómo hacerlo usando Vultr https://vultr.com, que es un proveedor muy estable, rentable y rápido con instancias en todo el mundo; los mismos principios se aplican a cualquier otro proveedor de servicios en la nube el que prefiera. 




## Lanzando instancias

Comencemos, iniciamos sesión en nuestro panel de proveedor de nube donde obtenemos varias opciones.

<img src="http://92.222.69.86/images/vultr1.png" width="800">

Elija una ubicación para el VPS, para esta prueba hemos elegido Miami.



<img src="http://92.222.69.86/images/vultr2.png" width="800">

Elija un tipo de servidor, nuestra billetera Linux se ejecuta en cualquier distribución de Linux, sin embargo, se recomienda usar Ubuntu 16.04 si desea compilar la billetera usted mismo (haremos esto en este tutorial). Puede seleccionar cualquier opción deseada, fuimos con un VPS básico de RAM de 1CPU / 512 MB.



#### Llaves SSH


It is recommended to use ssh-key to login instead of passwords, its far more secure and convenient.

Creating ssh-keys is out of the scope of this tutorial, but here are some good references on how to do this:

https://www.vultr.com/docs/how-do-i-generate-ssh-keys

https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2

https://docs.joyent.com/public-cloud/getting-started/ssh-keys/generating-an-ssh-key-manually/manually-generating-your-ssh-key-in-windows <  *esta es para los usuarios de Windows.*



Después de que hemos creado nuestra clave SSH, hacemos clic en "agregar nuevo”

<img src="http://92.222.69.86/images/vultr5.png" width="800">



Aquí podemos pegar su clave SSH, ingresar un nombre para ella y hacer clic en agregar la clave ssh.

<img src="http://92.222.69.86/images/vultr6.png" width="800">



## Iniciando sesi**ó**n en su VPS



****

Una vez que tenemos nuestras credenciales listas, iniciamos sesión y vemos la siguiente pantalla:

<img src="http://92.222.69.86/images/vultr3.png" width="800">



Siempre es bueno actualizar las bibliotecas instaladas, para eso tenemos que actualizar && apt upgrade y simplemente presionar enter cuando se le solicite. Esto actualizará todos los paquetes instalados y también instalará las actualizaciones de seguridad disponibles.

<img src="http://92.222.69.86/images/vultr4.png" width="800">

Una vez que terminemos la actualización, procedamos a instalar dependencias y clonar las fuentes de qtum y de Github.



### Compilar en Ubuntu

```
Este es un script de inicio rápido para compilar Qtum en Ubuntu


sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils git cmake libboost-all-dev
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt-get update
sudo apt-get install libdb4.8-dev libdb4.8++-dev

# If you want to build the Qt GUI:
sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler

git clone https://github.com/qtumproject/qtum --recursive
cd qtum

# Note autogen will prompt to install some more dependencies if needed
./autogen.sh
./configure 
make -j2
make install
```

La compilación de Qtum lleva un tiempo, depende en gran parte de los recursos de su VPS, puede tardar de 3 minutos a más de 20 minutos.

Una vez que el proceso haya finalizado, tendrá todos los archivos ejecutables de qtum en / usr / local / bin / puede verificar escribiendo 

`ls /usr/local/bin/`



### Lanzando Qtum daemon

 `qtumd -daemon`  ->  Esto inicia el daemon qtum y la cadena de bloques comienza a sincronizarse inmediatamente después del lanzamiento. Pueden transcurrir algunos minutos hasta que esté completamente sincronizado.

### Cifrando la billetera

Podemos encriptar la billetera en cualquier momento, es mejor hacerlo antes de seguir adelante.

Para hacer esto, escriba lo siguiente en la línea de comando: `qtum-cli encryptwallet tuclave`

esto encriptara la billetera y al mismo tiempo cerrara el servidor qtum, podran ver el siguiente mensaje:

`wallet encrypted; Qtum server stopping, restart to run with encrypted wallet. The keypool has been flushed and a new HD seed was generated (if you are using HD). You need to make a new backup.`

<img src="http://92.222.69.86/images/encrypt.jpg" width="800">

`qtum-cli getaccountaddress ""` -> Inmediatamente después de iniciar el daemon, puede obtener su dirección de billetera escribiendo esto.

Puede enviar monedas de Qtum a la dirección que acabamos de obtener del daemon, recuerde que esas transacciones requieren al menos 500 confirmaciones antes de que sean lo suficientemente maduras para hacer staking.



### Staking

Ahora que hemos esperado hasta que tengamos al menos 501 confirmaciones en nuestra transacción recibida, somos elegibles para staking, sin embargo, si nuestra billetera está encriptada (lo que hicimos por razones de seguridad) no podremos hacer staking, vamos a abrir nuestra billetera para staking usando la línea de comando !.

`qtum-cli walletpassphrase password 999999999`

¡El comando anterior desbloqueará la plataforma durante 31.6 años! eso debería ser suficiente por ahora. Tenga en cuenta que esto no desbloqueará su copia de seguridad, solo la billetera que se está ejecutando en este momento.

Ahora que hemos desbloqueado nuestra billetera, debemos esperar hasta que tengamos más de 501 confirmaciones para ser elegibles para el replanteo, si ya lo hacemos, es una cuestión de tiempo que variará según el peso de la red y el peso de su billetera.

#### Comprobando el saldo

Para comprobar su saldo, escriba `qtum-cli getinfo` this will show general information, including your available balance and balance in staking

#### Verificar transactiones 

Para verificar sus transacciones (entrantes y salientes) escriba `qtum-cli listtransactions` 

#### Verificar informacion de Staking

Para verificar la información de staking de Qtum, escriba `qtum-cli getstakinginfo`



### Consejos de Staking  

Staking depende realmente del peso de la red y del peso de tu billetera, que se basa en la cantidad de monedas que tienes, un mayor peso aumenta tus posibilidades de hagas staking un bloque.

Si tiene una gran cantidad de monedas, es una buena idea dividirlas en transacciones separadas, por ejemplo, si tiene 10,000 QTUM, es mejor enviar 10 transacciones de 1000 QTUM cada una a su billetera, cada una genera una entrada UTXO que tomará parte en el replanteo. Esto optimiza el proceso de replanteo y funciona mucho mejor que solo una gran entrada 10.000 QTUM.

Si desea dividir sus monedas en diferentes direcciones dentro de su billetera VPS, escriba lo siguiente para obtener nuevas direcciones dentro de su billetera: qtum-cli getnewaddress Cada vez que escriba esto, obtendrá una nueva dirección, QTUM puede generar cualquier cantidad de direcciones que desee, pero tenga en cuenta que si llega a mas de 100 direcciones nuevas, debería hacer una nueva copia de seguridad de su billetera.




### Copia de seguridad de billetera

Copia de seguridad de su billetera desde un VPS de Linux es diferente al compararlo con una computadora de escritorio, pero no demasiado complicado, hay varias maneras de hacerlo, y aquí hay algunos pasos que deberían funcionar en todos los principales sistemas operativos de escritorio.

****

Primero, descargaremos Filezilla, que es un servidor FTP / SFTP seguro y fácil de usar

https://filezilla-project.org

<img src="http://92.222.69.86/images/filezilla1.png" width="800">

La instalación es como cualquier otra aplicación de Windows.



<img src="http://92.222.69.86/images/filezilla2.png" width="800">

Cuando el instalador finaliza, iniciamos Filezilla y somos recibidos con esta pantalla, procedamos y agreguemos nuestra ssh-key creada anteriormente

Vamos a Editar -> Configuración -> SFTP. Esto nos dará la siguiente pantalla en la que podremos importar nuestra clave SSH.

<img src="http://92.222.69.86/images/filezilla3.png" width="800">



Tenga en cuenta que Filezilla solo acepta la clave privada que se crea cuando se generó la clave ssh.

<img src="http://92.222.69.86/images/filezilla4.png" width="800"> Aquí ya hemos agregado la clave ssh, ahora podemos iniciar sesión en nuestro servidor


<img src="http://92.222.69.86/images/filezilla5.png" width="800">


Ingresamos nuestro nombre de usuario + dirección IP de VPS (root en este caso), deje una contraseña en blanco porque estamos usando ssh-key para iniciar sesión<img src="http://92.222.69.86/images/filezilla6.png" width="800">


Simplemente presione Aceptar cuando se le solicite y podrá iniciar sesión.<img src="http://92.222.69.86/images/filezilla8.png" width="800">


<img src="http://92.222.69.86/images/filezilla9.png" width="800">


Aquí podemos ver la carpeta / root / de nuestro VPS, aquí es donde se ejecuta nuestra billetera y tiene la billetera almacenada en /root/.qtum, podemos continuar y hacer doble clic en la carpeta que nos mostrará lo siguiente:<img src="http://92.222.69.86/images/filezilla10.png" width="800">

Ahora todo lo que tenemos que hacer es desplazarnos hacia wallet.dat, hacer clic con el botón derecho y seleccionar descargar de la lista. Esto descargará el archivo wallet.dat a nuestra computadora, ¡hemos hecho una copia de seguridad de nuestra billetera Qtum !.