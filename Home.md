# Laboratorio de Redes y Comunicación de Datos #3

***

## 1. Introducción

Para el proyecto final del curso de Redes y Comunicación de Datos, se le asignó al grupo realizar un proyecto donde se demostrara los  conceptos adquiridos a lo largo de la asignatura. El proyecto consistía en construir y configurar una topología de red en donde se pueden encontrar varias redes tales como una red de hogar y una red de campus, conectadas entre sí mediante una red WAN. Con el fin de lograr de manera exitosa esta asignación, se hizo uso de la herramienta Cisco Packet Tracer para la construcción y simulación de la topología anteriormente mencionada, y la cual se mostrará con más detalle a continuación. Cabe mencionar que se trabajó en un archivo .pkt donde ya se habían realizado laboratorios y actividades previas del curso, con el fin de agilizar y completar de manera satisfactoria el proyecto. Por último, el grupo de trabajo revisó meticulosamente los pasos a seguir presentados en el documento dado por el docente, para así completar los ítems requeridos por el profesor y poder responder a las preguntas encontradas dentro del mismo.


***
## 2. Montaje

### 2.1 Dispositivos Utilizados 

Una vez finalizada la revisión de los aspectos clave y diseñado un paso a paso a seguir para el desarrollo del proyecto, el grupo se dispuso a partir de la topología dada a identificar y organizar los elementos y dispositivos en la herramienta Cisco Packet Tracer necesarios para la realización del proyecto. Se clasificó los elementos de red en dos grandes categorías o clasificaciones, la primera consistiendo en la capa a la cual pertenecían (donde se tomará en cuenta primordialmente capa 2 y capa 3) ó a partir de si son dispositivos intermedios o terminales. En la topología que fue armada, los dispositivos terminales fueron: trece PC's enumeradas del 0 al 11 ubicados en "campus", además de un PC adicional ubicado en la red de hogar "Mi casa inteligente" (PC 19). Tres laptops en la red "Campus" y una en la red de hogar. Una tablet en la red "campus", y un smartphone en red "campus" y otro en red "hogar". Los servidores son parte de los dispositivos terminales y dos pertenecen a la red "lan de servidores" y uno a la red "campus". Finalmente en la red de hogar se encuentran los dispositivos IoT tales como las puertas, la ventana, la cafetera, la Webcam, el ventilador y la lámpara. 

Para los dispositivos intermedios, se puede evidenciar la existencia de 5 switches (4 en la red "campus" y uno en la "lan de servidores"), 2 routers (uno perteneciente a la red WAN y otro que pertenece tanto a la red "campus" como a la misma WAN, esto ya que su puerto FastEthernet0/1 es parte de la red "campus" y el puerto serial1/1/0 pertenece a la WAN). Dentro de la red "campus" se pueden encontrar también un Access Point y un Wireless LAN Controller. Dentro de la red "mi casa inteligente" se puede encontrar un Home Gateway y un cable módem. Por la topología dada por el docente, se incluyó un cloud entre el router ISP de la WAN y el Cable Módem.

En la siguiente imagen (Imagen 1) los dispositivos terminales (o hosts) se identifican con un circulo de color rojo y los intermedios con un circulo de color azul. Los dispositivos amarillos son los dispositivos IoT (Internet of Things).

![Image1v](https://github.com/Sloac21/ProyectoFinalRedes/blob/4203692ec1cac26965bb2a6fb1c160dc5e11ed84/Imagen1.png)
> Imagen 1 - Elementos de Red.


### 2.2 Sala de Redes

Una vez organizada y clasificada la topología de red, el grupo de trabajo se dispuso a realizar un repaso y revisión al cableado estructurado que había sido utilizado en anteriores laboratorios para el curso de Redes. Dado que se ha trabajado a partir de este cableado estructurado durante el curso, fue sencillo de ensamblar e identificar los cambios necesarios para la topología dada. El cableado estructurado consistía inicialmente en realizar las conexiones desde los PC's (entradas FastEthernet) hasta cada montura de pared Jack 3. Una vez realizado este paso, se hicieron las conexiones desde el PunchDown 3 hasta cualquiera de los PunchDown del PatchPannel B. Es oportuno aclarar que este se encontraba en el Rack 1 y las conexiones realizadas fueron hechas utilizando cable de cobre. Con el fin de que los PunchDowns mantuvieran una lógica secuencial y un orden establecido en el cableado, el grupo de trabajo realizó un meticuloso trabajo obteniendo que el número de montura de pared "n" correspondiera al numero de PunchDown "m", donde fueron numerados de derecha a izquierda en el PatchPannel. Obteniendo así que la montura numero 0 se conectara al PunchDown numero 0 y así consecutivamente con todas las conexiones. Para finalizar, se realizó el cableado entre los racks por medio de los PatchPannels de interconexión (1, 2, 3 y 4). En la siguiente tabla de puede ilustrar las conexiones anteriormente explicadas (Tabla 1).

![Tabla 1](https://github.com/Sloac21/WikiLab2/blob/7f627d941d85f8d9dfd2954aabe4fd760179d73b/Tabla%20distribucion%20patchpannels%20de%20interconexion.png)
> Tabla 1 - Disposición PunchDowns de PatchPannels de Interconexión.


Por último, pero no menos importante, se organizaron todos los cables que iban desde la sala de redes hasta la sala de cableado, como se muestra en la siguiente Imagen 2.

![Image1](https://github.com/mnuP/WikiLab2/blob/main/SaladeRedesIMG.png)
> Imagen 2 - Sala de Redes.


### 2.3 Topología

Para construir la topología requerida para el proyecto se hizo uso de la ilustración dada en el documento del proyecto y dado que se tenía el cableado estructurado (ver 2.2), se logró armar con facilidad la topología. No obstante, en la topología que se le presentó al grupo de trabajo, se puede observar como dicha topología cuenta con una WAN, la cual contiene 2 LAN, etiquetadas como "lan de servidores" y "lan mi casa inteligente"; y una red etiquetada como "red campus".

#### 2.3.1 Subneteo

La información de direccionamiento que sería utilizada para las interfaces de red de los nodos terminales, requiere ser configurada por el protocolo DHCP, exceptuando las interfaces de los routers y servidores (se asignan manualmente). Para las redes y enlaces WAN, se requería formular y llevar a cabo un esquema de direccionamiento IPv4, teniendo en cuenta los espacios de direccionamiento dados. En la "lan de servidores", se brindó el espacio de direccionamiento: 209.175.50+X.1/24 considerando que esta requería de 30 clientes. En la "lan mi casa inteligente", se  brindó el espacio de direccionamiento: 192.168.0+X.1/16 considerando que la lan requería de 254 clientes. Por último, la red "campus" debía tener el espacio de direccionamiento: 128.10+X.0.0/16. No obstante, la red "campus" utilizaba 5 Vlans, siendo estas Vlan 99: Nativa, Vlan 35: Biblioteca, Vlan 20: Estudiantes, Vlan 40: Profesores y Vlan 55: servicio técnico. Donde las Vlans 35, 20 y 40 requerían 950 clientes mientras que las Vlans 99 y 55 requerían de 254 clientes cada una.

Para cumplir con los requerimientos anteriormente mencionados, se realizó un subneteo a cada espacio de direccionamiento. Comenzando con el espacio de direccionamiento de la de "Campus" y con el fin de optimizar el espacio de direccionamiento dado pensando a futuro tener un buen espacio disponible a cualquier cambio deseado (tal como el crecimiento del numero de departamentos, es decir más VLANS) El desarrollo que se realizó consistió en utilizar el proceso de subneteo aprendido en clase, mas específicamente se empezó analizando el numero de clientes requeridos de mayor a menor, obteniendo tres subredes de 950 clientes y dos subredes de 254 por lo tanto el equipo, en función de la optimización del espacio, decidió utilizar una mascara de subred variable. El siguiente paso fue hallar la cantidad de dígitos binarios necesarios para construir el numero de usuarios requeridor por las primeras tres VLANs obteniendo 10 dígitos binarios (numero que indica la cantidad de ceros que se deben dejar libres en la mascara de subred), luego de esto para obtener la mascara de subred basta con realizar una simple operación restando los espacios binarios totales de la mascara (32) con en numero obtenido (10) teniendo /22 como resultado. Seguidamente se encontró el incremento a utilizar, este proceso consiste en tomar el valor del ultimo digito binario igual a 1 de la mascara de subred contando de izquierda a derecha obteniendo que el valor de 4 era el incremento a utilizar según nuestra mascara de subred obtenida. Finalmente encontramos los intervalos de cada una de las subredes, comenzando por la dirección dada para el espacio de direccionamiento (128.11.0.0) y sumando el incremento en el octeto correspondiente obteniendo un primer intervalo de 128.11.0.0-128.11.3.255, un segundo 128.11.4.0-128.11.7.255 y un tercero 128.11.8.0-128.11.11.255 correspondientes a las VLANs 20, 35 y 40 respectivamente. Luego de obtener las tres subredes de 950 clientes se procedió a realizar el mismo procedimiento con las dos subredes faltantes de 254 clientes, primero se halla el numero de dígitos binarios necesarios para escribir la cantidad de clientes obteniendo 8 dígitos y se realiza la resta con el numero total de dígitos de la mascara obteniendo la mascara /24, seguidamente se encuentra el incremento obteniendo el valor 1 y se crean los intervalos, siendo estos 128.11.12.0-128.11.12.255 y 128.11.13.0-128.11.13.255 correspondientes a las VLANs 55 y 99 respectivamente. Como resultado general se obtuvo una mascara de subred variable, en otras palabras, para las tres VLANS de 950 usuarios usamos /22 obteniendo 1022 clientes (host) disponibles para asignar. Por otro lado, en las dos VLANS de 254 usamos /24 obteniendo exactamente 254 clientes (host) disponibles para asignar.

Seguidamente se realizo el subneteo del espacio de direccionamiento destinado para la WAN, siendo este un proceso muchísimo mas corto ya que simplemente se tuvo que subdividir en dos subredes, una utilizada para la red entre el router de Campus e ISP y la otra entre el router ISP y el HomeGateaway. Por lo tanto, se utilizo una técnica distinta a la antes vista en el proceso de "campus" ya que en este caso en vez de reservar ceros para numero de clientes se reservaron unos para numero de redes. Esto quiere decir que en lugar de ver cuantos dígitos binarios eran necesario para escribir X numero de clientes, se verifico con cuantos dígitos se podía escribir el numero de redes necesarias (2) en este caso obteniendo 1 digito binario, el cual va a ser añadido a la mascara de subred del espacio de direccionamiento dado (11.130.3.0/24) obteniendo así una mascara de subred de /25 además de el incremento con un valor de 128. Con el incremento el equipo procedió a hallar los intervalos necesarios para cada red sumando el incremento al octeto correspondiente, obteniendo 11.130.1.0-11.130.127 y 11.130.3.128-11.130.3.255 para la red de Router campus a ISP y ISP a HomeGateaway respectivamente.

Finalmente, un proceso aun más simple se siguió para el espacio dado para la red LAN de servidores y la red LAN de Mi casa. Esto ya que estas dos redes no contaban con ninguna subred, por lo tanto no necesitaban reservar un espacio para cierto numero de redes o clientes. Gracias a este análisis el grupo decidió primero realizar un subneteo simple a la red LAN mi casa ya que el espacio para el numero de clientes con el que se contaba era inmenso, y el grupo lo consideraba exagerado para el numero de dispositivos que se podrían llegar a conectar en una red de hogar como esta. Por lo tanto, se busco reservar el espacio simplemente para 254 usuarios, a diferencia de los 65534 disponibles anteriormente (un numero absurdo para la red de hogar). Para ello se busco reservar una cantidad de ocho ceros para escribir el numero de usuarios (254) así obteniendo una nueva mascara de subred de /24. Seguidamente se obtiene el valor del incremento (1) y se suma en el octeto correspondiente obteniendo un primer intervalo de 192.168.1.0-192.168.1.255 siendo esta la subred que se utilizara para LAN mi casa. Finalmente, se analizó el espacio de direccionamiento de LAN servidores y se decidió utilizar todo el espacio sin realizar modificación alguna, esto debido a que no se pedía reservar ningún numero de usuario o de redes y además, a diferencia del espacio de LAN mi casa, este espacio brindaba un numero realista de clientes para el caso que se esta planteando (254 clientes). Toda esta información, de los cuatro procesos realizados se encuentra organizada e ilustrada en la Tabla de Subneteo (Imagen 3), construida a partir de los procesos mencionados anteriormente.


![Imagen 3](https://github.com/Sloac21/ProyectoFinalRedes/blob/main/tabla%20subneteo.png)
> Imagen 3 - Tabla de subneteo.


#### Direccionamiento

A partir del subneteo realizado y de tomar en cuenta la tabla de asignaciones VLANs brindada en el documento guía del proyecto[1] se construyó una tabla de direccionamiento, la cual describe la información de direccionamiento de cada uno de los Host y Switches asignada manualmente, además de los dispositivos configurados de forma dinámica utilizando el protocolo DHCP. Cabe recalcar que a pesar de que ciertos dispositivos se les asigna su información dinámicamente utilizando dicho protocolo, y se indica en la tabla con la palabra "DHCP_Campus" o "DHCP_HomeGateaway", aun así se ingresan datos como el default gateaway, mascara de subred y servidor DNS ya que a pesar de que esta información, como ya se dijo, se asigna dinámicamente los datos mencionados no varían a menos de que los dispositivos sean manualmente desconectados y cambiados de interfaz en los switches a los cuales se encuentran asignados (de esta forma cambiando a otra VLAN) y, consecuentemente, cambiando su información de mascara de subred y default gateaway. Esta tabla se ilustra en la Imagen 4.

![Image 4](https://github.com/Sloac21/ProyectoFinalRedes/blob/main/Tabla%20direccionamiento.png)
> Imagen 4 - Tabla de Direccionamiento.

Adicionalmente, el grupo encontro pertinente desarrollar una tabla adicional indicando las direcciones asignadas a cada una de las interfaces y subinterfaces de los routers, ademas de indicar a que red pertenecen, disponible en la Imagen 5.

![Image 5](https://github.com/Sloac21/ProyectoFinalRedes/blob/main/reuterU-ISP.png)
> Imagen 5 - Tabla IPs interfaces routers.

 
***

## 3. Configuración y Verificación.

### 3.1 Configuración básica

Para comenzar con la configuración básica de los dispositivos de la topología, el primer paso es configurar la información de direccionamiento de los switches, routers, servidores, access point, controlador y hosts a partir de la tabla de direccionamiento obtenida al realizar el subneteo (ver 2.3).

Esta configuración básica consistió en la asignación de las IP, mascaras de subred y puertos de enlace a los dispositivos. Como se mencionó anteriormente, existen ciertos dispositivos a los cuales se les asigna esta información de manera automática gracias al protocolo DHCP, mientras que otros dispositivos necesitaban tener esta configuración de forma manual.

#### 3.1.1 Configuración básica switches y routers

Para la configuración básica de los switches se abrió el apartado de "command line" y se ingresaron las líneas de comando respectivas para la asignación de un nombre, la contraseña del modo privilegiado, consola, vty y el mensaje del día. Sus respectivas líneas de comando se pueden encontrar en el material de estudio entregado por el docente[2]. Para los routers el procedimiento es exactamente el mismo que con los switches.

#### 3.1.2 Configuración básica controlador

Para la conexión de la red de los dispositivos inalámbricos en la red "Campus" se tuvo que configurar un controlador que gestionara los access points. Para la configuración básica de este, fue necesario asignarle una información de direccionamiento preliminar en el apartado de "management". Es decir, una dirección IP y máscara de subred cualesquiera, con el fin de poder acceder a la configuración final del controlador ingresando a partir de una PC en el apartado de "web browser" y en el navegador utilizando HTTPS y la IP asignada y añadir la información para el "login" que permite realizar la posterior configuración avanzada, la cual se explicará más adelante.

![Imagen 6](https://github.com/Sloac21/ProyectoFinalRedes/blob/a85589f31d9ef9a59c022fddb0ca2e6cdde64274/Controlador%20Basic%20Config%20Mangment.png)
> Imagen 6 - Información direccionamiento preliminar.

![Imagen 7](https://github.com/Sloac21/ProyectoFinalRedes/blob/a85589f31d9ef9a59c022fddb0ca2e6cdde64274/Login%20Controlador.png)
> Imagen 7 - Ingreso por HTTPS.

#### 3.1.3 Configuración hosts

Gracias a la configuración del servidor DHCP la configuración de los Host consiste en un proceso sumamente fácil. Por el lado de los PC's basta con simplemente seleccionar la opción de DHCP en "config", esto para que su información de direccionamiento sea asignada dinámicamente por el servidor. Por otro lado, para los dispositivos Wireless el proceso consiste en acceder a la sección de "config" -> Wireless0 y ahí configurar el SSID (nombre de la WLAN a la que nos queremos conectar) y seleccionar el tipo de autenticación (WPA/WPA-2) para ingresar la clave que en este caso es Cisco123. Finalmente cabe recalcar que para las laptops se debe realizar un proceso adicional que consiste en la implementación del modulo WPC300N para permitir la conexión Wireless.

#### 3.1.4 Configuración servidores

Para verificar que se asignó esta información de manera correcta a aquellos dispositivos configurados manualmente, se hizo uso de la tabla de subneteo para asignar la información correspondiente a cada uno es el apartado "config", para luego hacer una comparación y rectificar que dicha información fuera igual a la existente en la tabla de subneteo.

![Imagen 8](https://github.com/Sloac21/ProyectoFinalRedes/blob/35e8d06d88cb1e6908e56e7b761327506c9d185e/Servidor%20DNS%20Config%20Basica.png)
> Imagen 8 - Verificación direccionamiento servidor DNS.

![Imagen 9](https://github.com/Sloac21/ProyectoFinalRedes/blob/35e8d06d88cb1e6908e56e7b761327506c9d185e/SW%20ISP%20Config%20Basica.png)
> Imagen 9 - Verificación direccionamiento router ISP.

![Imagen 10](https://github.com/Sloac21/ProyectoFinalRedes/blob/35e8d06d88cb1e6908e56e7b761327506c9d185e/HomeGateaway%20Config%20Basica.png)
> Imagen 10- Verificación direccionamiento Home Gateway.

Para verificar que la información de direccionamiento por DHCP estuviera asignada de manera correcta, el grupo de trabajo así mismo revisó la asignación de IP y máscara de subred del servidor DHCP y que se hubiera configurado de manera completa la información (IP, máscara de subred, puerta de enlace) de aquellos dispositivos que contaban con las asignación mediante dicho protocolo.

![Imagen 11](https://github.com/Sloac21/ProyectoFinalRedes/blob/2a121e0af6cf3e7972f2dcd290bcd1f94bedbca1/Config%20Basica%20Servidor%20DHCP.png)
![Imagen](https://github.com/Sloac21/ProyectoFinalRedes/blob/2a121e0af6cf3e7972f2dcd290bcd1f94bedbca1/Config%20Basica%20Servidor%20DHCP%202.png)
> Imagen 11 - Asignacion IP mascara de subred y puerta de enlace.

![Imagen 12](https://github.com/Sloac21/ProyectoFinalRedes/blob/810e1794c1f5bf227944d2473f8590b03445ee66/Config%20Basica%20PC2.png)
> Imagen 12 - Verificación DHCP en PC 2. 

### 3.2 Configuración avanzada y creación de VLANs.

#### 3.2.1 Configuración avanzada (Wireless) controlador y access point [4]

Para la configuración avanzada del controlador, una vez ingresada la información del login y hecho este en la plataforma, se abrirá la herramienta para la configuración avanzada del controlador.

![Imagen 13](https://github.com/Sloac21/ProyectoFinalRedes/blob/1f8ae4bbff07692ff7b3dd5e2e7cec5ddcf4df79/Configuracion%20Controlador.png)
> Imagen 13 - Configuración avanzada controlador.

Estando ya en esta herramienta, se deben realizar diferentes pasos para el correcto funcionamiento del controlador, siendo el primero la creación de una interfaz preliminar para cada una de las Vlans con su respectivo numero utilizadas en la red "campus", así mismo, para cada instancia de las Vlans se ingresa los datos ("Vlan identifier", "IP address", "Netmask") correspondientes. A su vez, configurar que todas las instancias estén asignadas al puerto 1, debido a que este es que presenta la conexión entre el switch 3 y el controlador. El siguiente paso consiste en crear un nuevo perfil de la WAN, para la que se asigna el nombre de la red, se selecciona la "Interface" correspondiente de entre las instancias creadas anteriormente. Posteriormente en el apartado de seguridad, se selecciona el tipo de seguridad de la capa 2, para ello se selecciona WPA+WPA2, luego se selecciona la autenticación PSK ("Pre-Shared Key") y se establece la contraseña (en este caso se utilizo Cisco123 en cada una de las WLANs). Por último en la sección avanzada se habilita el "FlexConnect local switching" y "FlexConnect Local Auth" y se aplican los cambios. Este paso anterirmente mencionado (crear un nuevo perfil de la WLAN) se repite con cada Vlan existente en la topología y teniendo en cuenta que se quiere utilizar asignacion de informacion de direccionamiento de forma dinamica con el servidor DHCP se de ingresar la IP del servidor DHCP existente en la topología del proyecto.

![Imagen 14](https://github.com/Sloac21/ProyectoFinalRedes/blob/811b22b1755112a44fd8594cf36411373fb925ea/Instancias%20VLANS.png)
> Imagen 14 - Instancias preliminares Vlans.

![Imagen 15](https://github.com/Sloac21/ProyectoFinalRedes/blob/811b22b1755112a44fd8594cf36411373fb925ea/Instancia%20VLAN%2020.png)
> Imagen 15 - Información de la instancia de la Vlan 20.

![Imagen 16](https://github.com/Sloac21/ProyectoFinalRedes/blob/811b22b1755112a44fd8594cf36411373fb925ea/Perfiles%20WAN.png)
> Imagen 16 - Perfiles WAN.

![Imagen 17](https://github.com/Sloac21/ProyectoFinalRedes/blob/811b22b1755112a44fd8594cf36411373fb925ea/Config%20general%20WAN.png)
> Imagen 17 - Configuración WAN, apartado General.

![Imagen 18](https://github.com/Sloac21/ProyectoFinalRedes/blob/811b22b1755112a44fd8594cf36411373fb925ea/Seguridad%20capa%202%20WAN.png)
> Imagen 18 - Configuración WAN, apartado Seguridad.

![Imagen 19](https://github.com/Sloac21/ProyectoFinalRedes/blob/811b22b1755112a44fd8594cf36411373fb925ea/Flex%20WAN.png)
> Imagen 19 - Configuración WAN, apartado Avanzado.

Una vez finalizada la configuración avanzada del controlador para el correcto funcionamiento del access point se debe de asignar la IP del controlador en el mismo con el fin de interconectar estos dos dispositivos y que se puedan conectar de manera inalámbrica a la red los dispositivos.

![Imagen 20](https://github.com/Sloac21/ProyectoFinalRedes/blob/f4a2b045a0d8bcf03a9923497c8129eba1e30db6/Acces%20Point%20Conecciones.png)
> Imagen 20 - Access Point Conexiones.


#### 3.2.2 Configuración avanzada DHCP

Una vez realizada la configuración básica del servidor DHCP se debe de acceder al apartado de "services" del mismo y activar los servicios de DHCP en el puerto deseado. Al realizar esta activación se deberá de añadir cada una de las Vlans de la red "Campus" en este apartado. Cada una de ellas deberá ser agregada con la siguiente información: puerta de enlace, DNS server, primera IP, mascara de sub red y numero de usuarios. Una vez asignada esta información de direccionamiento se deberá agregar cada una de las Vlans con el mismos proceso hasta completar las 4 necesarias (VLAN: 20, 35, 40 y 55).

![Imagen 21](https://github.com/Sloac21/ProyectoFinalRedes/blob/ac19406f80b219796f8f64468fe5028ac0fea518/Asignacion%20Vlans%20servidor%20DHCP.png)
> Imagen 21 -Creación y asignación de Vlans Servidor DHCP.

#### 3.2.3 Configuración Avanzada Lan servidores

Una vez realizada la configuración básica de los servidores DNS y WEB se puede dar paso a la configuración avanzada. El primer paso es entrar al apartado se servicios del servidor WEB y activar el apartado HTTP (puerto 80) y desactivar el apartado HTTPS. Una vez hecha esta activación se deberá subir los archivos HTML, CSS y imágenes utilizadas para la pagina WEB hecha.

![Imagen 22](https://github.com/Sloac21/ProyectoFinalRedes/blob/1e2e45a77ed42ced79435e156b0a32c8a575f97d/Config%20Avanzada%20Servidor%20WEB.png)
> Imagen 22 -Configuración Servidor WEB.

Finalizada la configuración del servidor WEB se debe de configurar el servidor de DNS. Esta configuración consiste en ingresar al apartado de servicios del servidor y entrar a DNS. Estando en este apartado se asignara el nombre del dominio, en este caso será mcs.net (iniciales del grupo de trabajo), al igual que la IP del servidor WEB.

![Imagen 23](https://github.com/Sloac21/ProyectoFinalRedes/blob/3eff7a1b841dd1edf986f7f64d08dce28b81fb5f/Config%20Avanzada%20Servidor%20DNS.png)
> Imagen 23 -Configuración Servidor DNS.

#### 3.2.4 Configuración Avanzada Mi Casa Inteligente (Iot)

##### 3.2.4.1 Homegateaway

Para la configuración avanzada de Mi casa Inteligente y que funcionaran los dispositivos Iot se tuvo que realizar varios pasos para su correcto funcionamiento. El primer paso consistía en la configuración del HomeGateaway, el cual es el dispositivo central y más importante para la funcionalidad. Dado que es al cual se le conectarán de manera inalámbrica los dispositivos Iot y host, al igual, que el dispositivo que les dará salida al cloud (internet) a dichos elementos. Es por esta razón que el Homegateaway se le configuraron dos informaciones de direccionamiento una para la comunicación con el internet y la otra para la comunicación entre la misma LAN en el apartado de "config" respectivo.

![Imagen 24](https://github.com/Sloac21/ProyectoFinalRedes/blob/2294a2ab2b8a10c4e3d84716a65de1e069e0c292/Config%20Avanzada%20HG%20LAN.png)
> Imagen 24 - Configuración LAN Homegateaway.

![Imagen 25](https://github.com/Sloac21/ProyectoFinalRedes/blob/2294a2ab2b8a10c4e3d84716a65de1e069e0c292/Config%20Avanzada%20HG%20Internet.png)
> Imagen 25 - Configuración Internet Homegateway.

Al finalizar esta conexión se hace pertinente configurar en el apartado de "config" --> Wireless el SSID, el alcance del Homegateaway y el modo de autenticación (contraseña utilizada para ingresar el dispositivo). En este caso se decidió utilizar una cobertura de 500 metros y una autenticación de WPA2-PSK siendo la contraseña "cisco123"

![Imagen 26](https://github.com/Sloac21/ProyectoFinalRedes/blob/e831b29f277c158068d781169c4482213ebd1c7e/Config%20Avanzada%20HG%20wireless.png)
> Imagen 26 -Configuración Wireless.

Para finalizar, es pertinente mencionar que se debe utilizar un dispositivo (cable modem) para que sea posible la conexión entre el homegateaway y el cloud (internet). Este dispositivo se podría decir que es intermediario, ya que no se le debe de configurar ninguna información pero aun así es necesario para el funcionamiento de la red en packet tracer.

##### 3.2.4.2 Dispositivos IoT.

Una vez realizada la conexión del Home gateaway es pertinente que el siguiente paso a seguir sea la configuración de los dispositivos IoT. Dicha configuración consiste en entrar al apartado de "config" de cada uno de ellos y configurar en el apartado "wireless" la siguiente información. El SSID en cada uno de los dispositivos debe de coincidir con el SSID configurado en el home gateaway, en segundo lugar se deberá seleccionar la autenticación WPA2-PSk e ingresar la contraseña establecida en el home gatewaway (cisco123). Para finalizar en el apartado de "config" de cada uno de los dispositivos se deberá de escoger en el apartado IoT server el apartado Home Gateaway. Este proceso se deberá de realizar en todos los dispositivos IoT en la LAN Mi Casa Inteligente.

![Imagen 27](https://github.com/Sloac21/ProyectoFinalRedes/blob/1b5ffb371c8b22d0ff9e4428835dc15fed6bfad1/Config%20Avanzada%20IoT%20device%20Server.png)
> Imagen 27 -Ejemplo configuración Iot server.

![Imagen 28](https://github.com/Sloac21/ProyectoFinalRedes/blob/1b5ffb371c8b22d0ff9e4428835dc15fed6bfad1/Config%20Avanzada%20IoT%20wireless.png)
> Imagen 28 -Ejemplo configuración IoT wireless.

###### 3.2.4.3 Configuración Host

Para la configuración de los host se deberá de configurar de manera muy similar a los dispositivos IoT ya que es necesario ingresar a cada uno de ellos y en el apartado de config--> Wireless configurar el SSID para que coincida con el del Home Gateaway, al igual que la autenticación WPA2-PSk y la contraseña "cisco123". El host pc se deberá de conectar por medio de un cable fast ethernet al Home Gateaway y en la configuración del mismo se deberá hacer la comprobación de que su puerta de enlace sea la del Home Gateaway.

![Imagen 29](https://github.com/Sloac21/ProyectoFinalRedes/blob/f925e98d383dce05bef76ac3cfeeb46d856060e4/Config%20Avanzada%20Laptop.png)
> Imagen 29 -Ejemplo configuración Host.

#### 3.2.5 Configuración Avanzada Cloud

Para la configuración del Cloud el cual actúa como la representación del internet. Se le Devia de hacer una pequeña configuración, entrando a "config" en el apartado de "connections" y entrar a cable. Una vez ingresado se tuvo que agregar de manera manual la conexión por cable y los puertos para su correcto funcionamiento.

![Imagen 30](https://github.com/Sloac21/ProyectoFinalRedes/blob/e6b63e50afb16816ff68c601e37df1771856160c/Config%20Avanzada%20Cloud.png)
> Imagen 30 -Ejemplo configuración Cloud.

#### 3.2.6 Configuración Avanzada Per VLAN Rapid Spanning Tree y RIPv2

##### 3.2.6.1 Per Vlan Rapid Spanning Tree

Para configurar el protocolo Per Valn Rapid Spanning Tree e evitar los loops a la hora de la comunicación entres los Switches y que estos sean capaces de bloquear una Vlan si cerrase completamente. Se debe de seguir los siguientes comandos.

switch# configure terminal
switch(config)# spanning-tree mode rapid-pvst
switch(config)# spanning-tree vlan-range

Cabe aclarar que para el comando Vlan-range utilizamos desde la vlan 20 a la 99 con el fin de evitar los loops en la comunicación y bloquear las Vlans necesarias/utilizadas.

##### 3.2.6.2 RIPv2

Para configurar los router para que soportaran el enrutamiento RIPV2 se tuvo que realizar los siguientes pasos. El primero siendo ingresar al router e ingresar al command line interface donde por medio del comando show ip route se nos desplegará las redes que están conectadas directamente al router; estas se pueden identificar con el identificador "C". Una vez identificadas estas redes utilizando los siguientes comandos podremos activar el RIPV2.

Router rip

version 2

network: y se podrá la direcciones de las redes que aparezcan con el identificador "C"

Este proceso de deberá realizar en cada unos de los router que requieran soportar este enrutamiento, añadiendo las redes que aparezcan como se mencionó anteriormente con "C" y utilizando los comandos mencionados.

![Imagen 31](https://github.com/Sloac21/ProyectoFinalRedes/blob/807aa16d53a9e1e577983ec4c55fc3580929b8f5/Config%20Avanzada%20Ip%20Route.png)
> Imagen 31 -Ejemplo configuración RIPV2 en un Router.

En este caso del ejemplo (Imagen20), el paso a paso a seguir seria: show ip route, observar las redes conectadas con el identificador "C" y proceder a utilizar los comandos: Router rip, version 2, network 11.130.3.0, network... hasta haber completado todas las redes requeridas. Una vez realizado este proceso en los routers estos se encargarán de intercambiar información entre ellos sobres las redes disponibles en cada uno de ellos.

### 3.4 Verificación General 

#### 3.4.1 Verificación configuración routers y switches

Para comprobar que la configuración de los routers y switches fuera correcta se utilizo la Command line Interface. Para verificar la correcta configuración de los routers se utilizo el comando "show running-config" y comparar con la tabla de subneteo para verificar su correcta asignación de información.

![Imagen 32](https://github.com/Sloac21/ProyectoFinalRedes/blob/e6b63e50afb16816ff68c601e37df1771856160c/Verificacion%20Info%20Direccionamiento%20Sw.png)
> Imagen 32 -Verificación Información de direccionamiento SW.

![Imagen 33](https://github.com/Sloac21/ProyectoFinalRedes/blob/e6b63e50afb16816ff68c601e37df1771856160c/Verificacion%20Info%20Direccionamiento%20Router.png)
> Imagen 33 -Verifiación Información de direccionamiento Router.

#### 3.4.2 Verificación DHCP

Para comprobar el correcto funcionamiento del protocolo DHCP, se revisó meticulosamente que aquellos dispositivos que debían tener su información de direccionamiento dada por este protocolo lo tuvieran y que esta tuviera sentido. Es decir que tuviera asignada la dirección IP de manera correcta y perteneciese a la VLan si es que pertenecía a alguna de ellas. Que las puertas de enlace fuera la indicada, al igual, que la mascara de subred entre otra información de direccionamiento.

![Imagen 34](https://github.com/Sloac21/ProyectoFinalRedes/blob/4002f07501b7aebec8da783196a95a6a26745927/Verificacion%20PC.png)
> Imagen 34 -Verifiación Información de direccionamiento DHCP PC.

#### 3.4.3 Verificación asignación Vlans

Para verificar la correcta asignación de las Vlans se utilizó el comando "show vlans brief" en los switches y se comparó la asignación de los puertos a cada vlan con la tabla de asignaciones otorgada en el documento guía. Además, se comprobó su correcta asignación en el servidor DHCP en el apartado de servicios para que así cada uno de los dispositivos terminales que se encontrasen en cada una de las vlans tuvieran una información de direccionamiento correcta y acorde con la vlan a la que pertenecen.

![Imagen 35](https://github.com/Sloac21/ProyectoFinalRedes/blob/4002f07501b7aebec8da783196a95a6a26745927/Verificacion%20Vlan%20SW.png)
> Imagen 35 -Verificación Vlans Switches.

![Imagen 36](https://github.com/Sloac21/ProyectoFinalRedes/blob/4002f07501b7aebec8da783196a95a6a26745927/Verificacion%20Vlan%20servidores%20DHCP.png)
> Imagen 36 -Verificación Vlans Servidor DHCP.

#### 3.4.4 Verificación Conectividad Vlans

###### 3.4.4.1 Conectividad misma Vlan

Con el fin de verificar la conectividad entre mismas vlans se utilizo el comando "ping" en el apartado de Desktop y command line. Con el fin de realizar un ping entre dos PC's pertenecientes a la misma Vlan.

![Imagen 37](https://github.com/Sloac21/ProyectoFinalRedes/blob/4002f07501b7aebec8da783196a95a6a26745927/Ping%20Misma%20Vlan.png)
> Imagen 37 -Verificación conectividad misma VLAN.

###### 3.4.4.2 Conectividad diferente Vlan

Por el contrario, para comprobar la conectividad entre diferentes Vlans se utilizo el comando "ping" en el apartado de Desktop y command line. Con el fin de realizar un ping entre dos PC's pertenecientes a diferentes Vlans.

![Imagen 38](https://github.com/Sloac21/ProyectoFinalRedes/blob/4002f07501b7aebec8da783196a95a6a26745927/Ping%20Diferente%20Vlan.jpg)
> Imagen 38 -Verificación conectividad diferente VLAN.

#### 3.4.5 Verificación Socket-TCP

Para comprobar el Socket_TCP se debe ingresar al apartado de programación de alguno de los dispositivos y correr el código realizado y comprobar su correcto funcionamiento.

![Imagen 39](https://github.com/Sloac21/ProyectoFinalRedes/blob/4002f07501b7aebec8da783196a95a6a26745927/Verificacion%20Socket.jpg)
> Imagen 39 - Verificación Socket-TCP.

#### 3.4.6 Verificación RIPV2

Para verificar el correcto enrutamiento RIPV2 se debe de acceder al command line interface y utilizar el comando show ip-route. Una vez corrido este comando se podrá observar redes identificadas con "R", estas redes son la prueba que se configuro de manera correcta el RIPV2 ya que estas fueron aprendidas con Rip.

![Imagen 40](https://github.com/Sloac21/ProyectoFinalRedes/blob/4002f07501b7aebec8da783196a95a6a26745927/Verificacion%20RIPV2.png)
> Imagen 40 - Verificación RIPV2.

#### 3.4.7 Verificación servidores WEB Y DNS

Para comprobar el correcto funcionamiento de los servidores web y DNS es intentar ingresar a la pagina web (mcs.net) desde alguno de los pc. Si se logra acceder de manera correcta se puede concluir el correcto funcionamiento de ambos servidores.

![Imagen 41](https://github.com/Sloac21/ProyectoFinalRedes/blob/cb772aa8d23174e6fbebd888d19c377bcc64ebb2/Verificacion%20servidor%20web.png)
> Imagen 41 - Verificación Servidores WEB Y DNS.

#### 3.4.8 Verificación Acceso a gestión IoT

Para verificar que los host de mi casa inteligente y dispositivos IoT fueron configurados de manera correcta se debe realizar dos verificaciones. La primera siendo entrar a alguno de los dispositivos en el apartado de desktop-->IoT monitor y acceder a este utilizando el usuario y contraseña "admin". Si se logra ingresar de manera exitosa se puede deducir que es configuro de manera correcta el host. Ahora bien, en este apartado se puede comprobar si se configuraron de manera correcta los dispositivos Iot si todos aparecen en el IoT monitor.

![Imagen 42](https://github.com/Sloac21/ProyectoFinalRedes/blob/cb772aa8d23174e6fbebd888d19c377bcc64ebb2/Ingreso%20IoT%20Monitor.png)
> Imagen 42 - Ingreso IoT monitor.

![Imagen 43](https://github.com/Sloac21/ProyectoFinalRedes/blob/cb772aa8d23174e6fbebd888d19c377bcc64ebb2/Dispositivo%20IoT%20Monitor.png)
> Imagen 43 - Dispositivos IoT en el Monitor.

#### 3.4.9 Verificación controlar dispositivos IoT

Para verificar el correcto funcionamiento del IoT en la casa inteligente es ingresar al IoT monitor y desde este controlar alguno de los dispositivos disponibles.

![Imagen 44](https://github.com/Sloac21/ProyectoFinalRedes/blob/cb772aa8d23174e6fbebd888d19c377bcc64ebb2/Controlar%20dispositivos%20IoT%20.png)
> Imagen 44 - Apertura garage IoT.

#### 3.4.10 Verificación acceso a pagina WEB

Con el fin de verificar que todos los host pueden acceder a la pagina WEB se debe de acceder a web browser y buscar la página web mcs.net y verificar que se abra de manera correcta.

![Imagen 45](https://github.com/Sloac21/ProyectoFinalRedes/blob/cb772aa8d23174e6fbebd888d19c377bcc64ebb2/Verificacion%20Web%20IoT.png)
> Imagen 45 - Verificación página web.



***
## 4. RESULTADOS Y ANÁLISIS

### 4.1 Pregunta 1

Evaluar el flujo bidireccional de datos generado al acceder a la página alojada en el servidor Web por los nodos terminales de las diferentes redes que conforman la topología de la Figura 1, utilizando el servicio DNS. Justifique su análisis utilizando capturas con el simulador y los filtros de paquetes de Cisco Packet Tracer.

Para dar respuesta a esta pregunta se debe utilizar la herramienta de simulación que brinda cisco Packet Tracer. Sin haberlo encendido, se debe de ingresar a uno de los PC(en este caso el pc1) y desde el apartado de WEB Desktop ingresar al pagina mcs.net y oprimir el botón go. Al oprimirlo se podrá observar en el apartado de simulación el request realizado por el PC1 hacia el servidor web. Este proceso consistió en 6 grandes pasos, siendo el primero la salida del request hacia el Sw1. El cual al identificar que este request no pertenecía a la red de Campus lo mandaría directamente a su puerta de enlace, es decir al router de la Universidad. Una vez haya llegado el router se encargara de mandar el request al router ISP. Del router ISP se identificará que el request va dirigido a la lan de servidores y lo mandará al SW0. EL cual se encargará una vez identificado que es un request para la página web entrara al servidor de DNS y de este para finalizar el proceso al servidor web. A pesar de ser complicado se le puede realizar un seguimiento a este por medio de la simulación; como se puede observar a continuación.


![Imagen 46](https://github.com/Sloac21/ProyectoFinalRedes/blob/a35a30f2cfb4f7f927efe06dae823f5de9220775/Request%20PC1%20Para%20el%20Servidor%20DNS.png)
> Imagen 46 - Request PC1 al servidor web.

![Imagen 47](https://github.com/Sloac21/ProyectoFinalRedes/blob/a35a30f2cfb4f7f927efe06dae823f5de9220775/Reuqest%20PC1%20llega%20SW1.png)
> Imagen 47 - Request PC1 llega al SW1.

![Imagen 48](https://github.com/Sloac21/ProyectoFinalRedes/blob/a35a30f2cfb4f7f927efe06dae823f5de9220775/Request%20PC1%20llega%20al%20Router%20Universidad.png)
> Imagen 48 - Request PC1 llega al Router Universidad.

![Imagen 49](https://github.com/Sloac21/ProyectoFinalRedes/blob/a35a30f2cfb4f7f927efe06dae823f5de9220775/Request%20PC1%20llega%20al%20Router%20ISP.png)
> Imagen 49 - Request PC1 llega al Router ISP.

![Imagen 50](https://github.com/Sloac21/ProyectoFinalRedes/blob/a35a30f2cfb4f7f927efe06dae823f5de9220775/Request%20PC1%20llega%20al%20Sw0.png)
> Imagen 50 - Request PC1 llega al Router SW0.

![Imagen 51](https://github.com/Sloac21/ProyectoFinalRedes/blob/a35a30f2cfb4f7f927efe06dae823f5de9220775/Request%20PC1%20llega%20al%20Servidor%20DNS.png)
> Imagen 51 - Request PC1 llega al servidor DNS.

### 4.2 Pregunta 2

Evaluar el flujo bidireccional de datos generado al acceder desde los nodos terminales, tipo smartphone y Laptop pertenecientes a la LAN Mi Casa “Inteligente”, a la interfaz gráfica de gestión de los dispositivos de Internet de las Cosas que se incluyen en Mi Casa “Inteligente”. Justifique su análisis utilizando capturas con el simulador y los filtros de paquetes de Cisco Packet Tracer.

Similar a la anterior pregunta, para dar respuesta a esta pregunta se debe de utilizar la herramienta de simulación que brinda cisco Packet Tracer. En este caso una vez abierta la herramienta del simulador se deberá de utilizar uno de los dispositivos conectados al HOME GATEAWAY de la LAN Mi Casa Inteligente e ingresar al IoT monitor desde la misma. Una vez se pueda observar el request en el simulador se le puede dar inicio al mismo para observar su comportamiento. Este saldrá del laptop0 y se dirigirá al HOME GATEAWAY donde le dará salida al request al cloud (internet). Una vez llegue al internet volverá al HOME GATEAWAY donde se encargara de mandarle individualmente a cada uno de los dispositivos IoT el request realizado por el laptop0, con el fin de dar conexión y acceso al mismo para poder controlarlos de manera inalámbrica. Como se puede observar a continuación.

![Imagen 52](https://github.com/Sloac21/ProyectoFinalRedes/blob/a35a30f2cfb4f7f927efe06dae823f5de9220775/Laptop0%20Request%20llega%20IoT%20Monitor.png)
> Imagen 52 - Request laptop 0 al IoT monitor.

![Imagen 53](https://github.com/Sloac21/ProyectoFinalRedes/blob/a35a30f2cfb4f7f927efe06dae823f5de9220775/Laptop0%20Request%20llega%20al%20HOME%20GATEAWAY.png)
> Imagen 53 - Request laptop0 llega al HOME GATEAWAY.

![Imagen 54](https://github.com/Sloac21/ProyectoFinalRedes/blob/a35a30f2cfb4f7f927efe06dae823f5de9220775/Laptop0%20Request%20llega%20al%20HOME%20GATEAWAY%20y%20manda%20TCP%20a%20los%20dispo%20IoT.png)
> Imagen 54 - Request laptop0 llega al HOME GATEAWAY desde el internet y manda TCP a los dispositivos IoT .

### 4.3 Pregunta 3

Evaluar el flujo bidireccional de datos generado por los PCs de la red “Campus” al ejecutar el script cliente basado en socket TCP y al conectarse con el servidor socket-TCP corriendo en el Servidor Web. Justifique su análisis utilizando capturas con el simulador y los filtros de paquetes de Cisco Packet Tracer.

Para finalizar, Para dar respuesta a esta pregunta se debe utilizar la herramienta de simulación que brinda cisco Pcket Tracer. Antes de darle inicio al mismo se debe de abrir el PC0 y el servidor Web y entrar en ambos al apartado de programming. EN este ya se encontrar programado el protocolo Socket y se deberá de poner a correr ambos al mismo tiempo. Una vez se puedan observar ambos en la simulación se le puede dar inicio a la misma. El  proceso que seguirán ambos dispositivos es salir de sus redes LAN y lograr llegar a su respectivo destino para poder realizar la comunicación y comprobación de la conectividad entre ambos. Por el lado del PC0, su recorrido será SW1, router universidad, router ISP y SW0. Por el, contrario el Servidor WEB seguirá el mismo camino pero de manera contraria. SW0, router ISP, router Universidad, SW1. En este caso se realizó un pequeño seguimiento de ambos procesos.

![Imagen 55](https://github.com/Sloac21/ProyectoFinalRedes/blob/a35a30f2cfb4f7f927efe06dae823f5de9220775/Socket%20PC-Servidor%20Web.png)
> Imagen 55 - Soquet PC y Servidor WEB.

![Imagen 56](https://github.com/Sloac21/ProyectoFinalRedes/blob/a35a30f2cfb4f7f927efe06dae823f5de9220775/Socket%20Servidor%20SW1.png)
> Imagen 56 - Soquet Servidor SW0.

![Imagen 57](https://github.com/Sloac21/ProyectoFinalRedes/blob/a35a30f2cfb4f7f927efe06dae823f5de9220775/Socket%20servidor%20llega%20al%20Router%20ISP.png)
> Imagen 57 - Soquet Servidor ISP.

![Imagen 58](https://github.com/Sloac21/ProyectoFinalRedes/blob/a35a30f2cfb4f7f927efe06dae823f5de9220775/Socket%20PC%20llega%20al%20SW1.png)
> Imagen 58 - Soquet PC0 SW1.

![Imagen 59](https://github.com/Sloac21/ProyectoFinalRedes/blob/a35a30f2cfb4f7f927efe06dae823f5de9220775/Socket%20PC%20llega%20al%20router%20U.png)
> Imagen 59 - Soquet PC0 Router Universidad.


***
## 5. Retos y Recomendaciones del grupo de trabajo

El reto más relevante se vio relacionado con la configuracion del WLC y access point. Esto, debido a que cisco packet tracer parece no estar optimizado en este apartado por lo que realizar la conexion y configuracion desde la interfaz de usuario del WLC tomaba mucho tiempo de espera. Al momento de relizar la configuracion inicial el tiempo de espera era tan grande que el grupo intuyo que se estaba cometiendo un error y que no se estaba logrando concretar la conexion, perdiendo un tiempo importante para el desarrollo del proyecto. Sin embargo, al no encontrar ningun problema se dejo cargar por varios minutos la interfaz hasta que finalmente aparecio. Este fue el reto mas grande en todo el desarrollo del curso y se podria decir que el "unico" en el desarrollo del proyecto encontrado por el grupo ya que los demas se pueden considerar irrelevantes ya que no suponieron dedicar un tiempo extra para solventar ningun error.

Por último, pero no menos importante, el grupo de trabajo cuenta con varias recomendaciones para todo el que tenga el gusto o la necesidad de usar este informe de proyecto final como inspiración o guía de trabajo. Como recomendaciones generales el grupo de trabajo invita a que a la hora de realizar trabajos como este, es importante ser muy meticuloso y/o detallista en las adiciones, cambios, etc que se le hagan a la topología de trabajo; es importante llevar un orden establecido, ser coherente en las conexiones entre dispositivos y llevar un correcto seguimiento de la información que se maneje (como pueden ser las IP, tablas de direccionamiento, Vlans, etc). Esto es muy importante ya que además de ahorrar tiempo valioso, permitió al grupo de trabajo poder reconocer cada aspecto de la topología y el proyecto en caso de una falla o algún tipo de contratiempo. La buena organización de estos aspectos sirvió para poder dar rápida corrección o solución a cualquier problema, comando mal escrito, dirección mal ingresada y demás, existente en la topología.

***
## 6. Conclusiones

En conclusión, la realización del proyecto final fue un éxito. Las necesidades de la topología de red se vieron satisfechas, así como esta presenta un rendimiento adecuado, así como dicha topología permite comunicación de los dispositivos tanto dentro como fuera de sus respectivas redes. Las preguntas planteadas por el docente dentro del documento dado fueron resueltas correctamente y los objetivos establecidos por el grupo de trabajo se cumplieron de manera satisfactoria. Fue posible crear y configurar la red WAN con redes "campus" y "mi casa inteligente". Así mismo, se logró configurar los diferentes servicios requeridos por la topología y tanto simular como analizar sus flujos de datos. A pesar de las dificultades y retos que surgieron a lo largo del proyecto, el grupo de trabajo se vio en la capacidad de salir adelante y plantear soluciones efectivas y rápidas. El grupo de trabajo quiere hacer mención de que gracias al material de estudio y las herramientas brindadas a lo largo del curso, fue posible trabajar de mejor manera este proyecto. Especialmente se quiere hacer mención del curso Cisco Networking Essentials, el cual brinda más herramientas, conocimientos y estrategias para realizar este tipo de trabajos y de mejor forma.

***

***
## 7. Referencias

[1] J. M. Aranda, "Proyecto Final", 2023, Documento Proyecto Final, Chía, Colombia.

[2] J. M. Aranda, "Lecture#3", Cisco Switch - Basic configuration. Slides, Chía, Colombia, Content Library.

[3] "Cisco Packet Tracer - Skills for All". skillsforall. https://skillsforall.com/learningcollections/cisco-packet-tracer (accedido el 3 de abril de 2023).

[4] Video Configuracion Wireless LAN Controller
C. Augusto, “Configure Cisco 3504 Wireless LAN Controller (WLC) with VLANs,” YouTube. Mar. 06, 2021. Accessed: May 19, 2023. [YouTube Video]. Available: https://www.youtube.com/watch?v=bN8Rh6-QjEY
‌

