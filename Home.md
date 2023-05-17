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

La información de direccionamiento que sería utilizada para las interfaces de red de los nodos terminales, requiere ser configurada por el protocolo DHCP, exceptuando las interfaces de los routers y servidores (se asignan manualmente). Para las redes y enlaces WAN, se requería formular y llevar a cabo un esquema de direccionamiento IPv4, teniendo en cuenta los espacios de direccionamiento dados. En la "lan de servidores", se brindó el espacio de direccionamiento: 209.175.50+X.1/24 y considerando que esta requería de 30 clientes. En la "lan mi casa inteligente", se  brindó el espacio de direccionamiento: 192.168.0+X.1/16 y considerando que la lan requería de 254 clientes. Por último, la red "campus" debía tener el espacio de direccionamiento: 128.10+X.0.0/16. No obstante, la red "campus" utilizaba 5 Vlans, siendo estas Vlan 99: Nativa, Vlan 35: Biblioteca, Vlan 20: Estudiantes, Vlan 40: Profesores y Vlan 55: servicio técnico. Donde las Vlans 35, 20 y 40 requerían 950 clientes. Mientras que las Vlans 99 y 55 requerían de 254 clientes cada una.

Para cumplir con los requerimientos anteriormente mencionados, se realizó un subneteo a cada espacio de direccionamiento. Comenzando con el espacio de direccionamiento de la de "Campus" y con el fin de optimizar el espacio de direccionamiento dado pensando a futuro tener un buen espacio disponible a cualquier cambio deseado(tal como el crecimiento del numero de departamentos, es decir más VLANS) El desarrollo que se realizó consistio en utilizar el proceso de subneteo aprendido en clase, mas especificamente se empezo analizando el numero de clientes requeridos de mayor a menor, obteniendo tres subredes de 950 clientes y dos subredes de 254 por lo tanto el equipo, en funcion de la optimizacion del espacio, decidio utilizar una mascara de subred variable. El siguiente paso fue hallar la cantidad de digitos binarios necesarios para construir el numero de usuarios requeridor por las primeras tres VLANs obteniendo 10 digitos binarios (numero que indica la cantidad de ceros que se deben dejar libres en la mascara de subred), luego de esto para obtener la mascara de subred basta con realizar una simple operacion restando los espacios binarios totales de la mascara (32) con en numero obtenido (10) teniendo /22 como resultado. Seguidamente se encontro el incremento a utilizar, este proceso consiste en tomar el valor del ultimo digito binario igual a 1 de la mascara de subred contando de izquierda a derecha obteniendo que el valor de 4 era el incremento a utilizar segun nuestra mascara de subred obtenida. Finalmente encontramos los intervalos de cada una de las subredes, comenzando por la direccion dada para el espacio de direccionamiento (128.11.0.0) y sumando el incremento en el octeto correspondiente obteniendo un primer intervalo de 128.11.0.0-128.11.3.255, un segundo 128.11.4.0-128.11.7.255 y un tercero 128.11.8.0-128.11.11.255 correspondientes a las VLANs 20, 35 y 40 respectivamente. Luego de obtener las tres subredes de 950 clientes se procedio a realizar el mismo procedimiento con las dos subredes faltantes de 254 clientes, primero se halla el numero de digitos binarios necesarios para escribir la cantidad de clientes obteniendo 8 digitos y se realiza la resta con el numero total de digitos de la mascara obteniendo la mascara /24, seguidamente se encuentra el incremento obteniendo el valor 1 y se crean los intervalos, siendo estos 128.11.12.0-128.11.12.255 y 128.11.13.0-128.11.13.255 correspondientes a las VLANs 55 y 99 respectivamente. Como resultado general se obtuvo una mascara de subred variable, en otras palabras, para las tres VLANS de 950 usuarios usamos /22 obteniendo 1022 clientes (host) disponibles para asignar. Por otro lado, en las dos VLANS de 254 usamos /24 obteniendo exactamente 254 clientes (host) disponibles para asignar.

Seguidamente se realizo el subneteo del espacio de direccionamiento destinado para la WAN, siendo este un proceso muchisimo mas corto ya que simplemente se tuvo que subdividir en dos subredes, una utilizada para la red entre el router de Campus e ISP y la otra entre el router ISP y el HomeGateaway. Por lo tanto, se utilizo una tecnica distinta a la antes vista en el proceso de "campus" ya que en este caso en vez de reservar ceros para numero de clientes se reservaron unos para numero de redes. Esto quiere decir que en lugar de ver cuantos digitos binarios eran necesario para escribir X numero de clientes, se verifico con cuantos digitos se podia escribir el numero de redes necesarias (2) en este caso obteniendo 1 digito binario, el cual va a ser añadido a la mascara de subred del espacio de direccionamiento dado (11.130.3.0/24) obteniendo asi una mascara de subred de /25 ademas de el incremento con un valor de 128. Con el incremento el equipo procedio a hallar los intervalor necesarios para cada red sumando el incremento al octeto correspondiente, obteniendo 11.130.1.0-11.130.127 y 11.130.3.128-11.130.3.255 para la red de Router campus a ISP y ISP a homeGateaway respectivamente.

Finalmente, un proceso aun mas simple se siguio para el espacio dado para la red LAN de servidores y la red lAN de Mi casa. Esto ya que estas dos redes no contaban con ninguna subred, por lo tanto no necesitaban reservar un espacio para cierto numero de redes o clientes. Gracias a este analisis el grupo decidio primero realizar un subneteo simple a la red LAN mi casa ya que el espacio para el numero de clientes con el que se contaba era inmenso, y el grupo lo consideraba exagerado para el numero de dispositivos que se podrian llegar a conectar en una red de hogar como esta. Por lo tanto, se busco reservar el espacio simplemente para 254 usuarios, a diferencia de los 65534 disponibles anteriormente (un numero absurdo para la red de hogar). Para ello se busco reservar una cantidad de ocho ceros para escribir el numero de usuarios (254) asi obteniendo una nueva mascara de subred de /24. Seguidamente se obtiene el valor del incremento (1) y se suma en el octeto correspondiente obteniendo un primer intervalo de 192.168.1.0-192.168.1.255 siendo esta la subred que se utilizara para LAN mi casa. Finalmente, se analizo el espacio de direccionamiento de LAN servidores y se decidio utilizar todo el espacio sin realizar modificacion alguna, esto debido a que no se pedia reservar ningun numero de usuario o de redes y ademas, a diferencia del espacio de LAN mi casa, este espacio brindaba un numero realista de clientes para el caso que se esta planteando (254 clientes). Toda esta informacion, de los cuatro procesos realizados se encuentra organizada e ilustrada en la Tabla de Subnenteo (Imagen 3), contruida a partir de los procesos mencionados anteriormente.


![Imagen 3](https://github.com/Sloac21/ProyectoFinalRedes/blob/main/tabla%20subneteo.png)
> Imagen 3 - Tabla de subneteo.


Para realizar el subneteo se contaban con muchos caminos y rutas posibles para lograrlo. Sin embargo, el grupo decidió ceñirse la los requerimientos de la forma más puntual posible, esto con el fin de optimizar el espacio de direccionamiento dado y así pensando a futuro tener un buen espacio disponible a cualquier cambio deseado, tal como el crecimiento del numero de departamentos, es decir más VLANS. El procedimiento que se realizó para lograr esto fue utilizando una mascara de subred variable, en otras palabras, para las tres VLANS de 950 usuarios usamos /22 obteniendo 1022 clientes (host) disponibles para asignar. Por otro lado, en las dos VLANS de 254 usamos /24 obteniendo exactamente 254 clientes (host) disponibles para asignar. Al realizar esto, podemos decir que se logró ser lo más exacto posible con el numero de clientes disponibles, previendo cualquier cambio que pueda surgir en el futuro. Dicho anteriormente, uno de los aspectos mas importantes a mencionar y resaltar es que las máscaras de subred utilizadas son variables, por lo cual el espacio utilizado está optimizado de la mayor forma posible. Con el fin de utilizar de la manera más eficiente el espacio de direccionamiento dado y estar preparados de la mejor manera para futuros imprevistos o cambios  dados en la compañía. El proceso realizado se pude ver en detalle en el anexo numero 4 [4]. Finalmente, a partir del subneteo realizado se construyó la tabla de direccionamiento (Imagen 3), una herramienta clave para la configuración de direccionamiento de los dispositivos utilizados en la practica.

![Image 3](https://github.com/Sloac21/WikiLab3/blob/b052f2f4e96bf86e157b9e5d871896803b726220/Tabla%20Direccionamiento.jpg)
> Imagen 4 - Tabla de Direccionamiento.

 
***

## 3. Configuración y Verificación.

### 3.1 Configuración básica

Para comenzar con la configuración básica de los dispositivos de la topología, el primer paso es configurar la información de direccionamiento de los switches, routers, servidores, access point, controlador y hosts a partir de la tabla de direccionamiento obtenida al realizar el subneteo (ver 2.3).

Esta configuración básica consistió en la asignación de las IP, mascaras de subred y puertos de enlace a los dispositivos. Como se mencionó anteriormente, existen ciertos dispositivos a los cuales se les asigna esta información de manera automática gracias al protocolo DHCP, mientras que otros dispositivos necesitaban tener esta configuración de forma manual.

Para la conexion de la red inalambrica de los dispositivos inalambricos en la red "Campus" se tuvo que configurar un controlador que gestionara los access points. Para la configuración básica de este, fue necesario asignarle una información de direccionamiento preliminar en el apartado de "management". Es decir, una dirección IP y máscara de subred cualesquiera, con el fin de poder acceder a la configuración final del controlador ingresando a partir de una PC en el apartado de "web browser" y en el navegador utilizando HTTPS y la IP asignada y añadir la información para el "login".

![Imagen 5](https://github.com/Sloac21/ProyectoFinalRedes/blob/a85589f31d9ef9a59c022fddb0ca2e6cdde64274/Controlador%20Basic%20Config%20Mangment.png)
> Imagen 5 - Información direccionamiento preliminar.

![Imagen 6](https://github.com/Sloac21/ProyectoFinalRedes/blob/a85589f31d9ef9a59c022fddb0ca2e6cdde64274/Login%20Controlador.png)
> Imagen 6 - Ingreso por HTTPS.

Para verificar que se asignó esta información de manera correcta a aquellos dispositivos configurados manualmente, se utilizó la tabla de subneteo y se ingresó a cada uno de los dispositivos en el apartado "config" y se verificó que fuera igual a la de la tabla de subneteo y se hizo una comparación.

![Imagen 7](https://github.com/Sloac21/ProyectoFinalRedes/blob/35e8d06d88cb1e6908e56e7b761327506c9d185e/Servidor%20DNS%20Config%20Basica.png)
> Imagen 7 - Verificación direccionamiento servidor DNS.

![Imagen 8](https://github.com/Sloac21/ProyectoFinalRedes/blob/35e8d06d88cb1e6908e56e7b761327506c9d185e/SW%20ISP%20Config%20Basica.png)
> Imagen 8 - Verificación direccionamiento switch ISP.

![Imagen 9](https://github.com/Sloac21/ProyectoFinalRedes/blob/35e8d06d88cb1e6908e56e7b761327506c9d185e/HomeGateaway%20Config%20Basica.png)
> Imagen 9 - Verificación direccionamiento Home Gateway.

Para verificar la correcta asignación de información de direccionamiento por DHCP, se verificó la correcta asignacion de la ip y mascara de subred del servidor DHCP y que se hubiera configurado de manera completa la información (IP, máscara de subred, Puerta de enlace) de aquellos dispositivo que de manera automatica dada este protocolo se configurara la informacion de direccionamiento de manera automatica.

![Imagen 10](https://github.com/Sloac21/ProyectoFinalRedes/blob/2a121e0af6cf3e7972f2dcd290bcd1f94bedbca1/Config%20Basica%20Servidor%20DHCP.png)
![Imagen](https://github.com/Sloac21/ProyectoFinalRedes/blob/2a121e0af6cf3e7972f2dcd290bcd1f94bedbca1/Config%20Basica%20Servidor%20DHCP%202.png)
> Imagen 10 - Asignacion IP mascara de subred y puerta de enlace.

![Imagen 11](https://github.com/Sloac21/ProyectoFinalRedes/blob/810e1794c1f5bf227944d2473f8590b03445ee66/Config%20Basica%20PC2.png)
> Imagen 11 - Verificación DHCP en PC 2. 

### 3.2 Configuración avanzada y creación de VLANs.

#### 3.2.1 Configuración avanzada (Wirless) controlador y access point

Para la configuración avanzada del controlador, una vez ingresada la información del login y hecho el login en la plataforma, se abrirá la herramienta para la configuración avanzada del controlador.

![Imagen 12](https://github.com/Sloac21/ProyectoFinalRedes/blob/1f8ae4bbff07692ff7b3dd5e2e7cec5ddcf4df79/Configuracion%20Controlador.png)
> Imagen 12 - Configuración avanzada controlador.

Estando ya en esta herramienta, se deben realizar diferentes pasos para el correcto funcionamiento del controlador, siendo el primero la creación de una instancia preliminar de cada una de las Vlans con su respectivo numero utilizadas en la red "campus". A su vez, configurar que todas estén asignadas al puerto 1. Es decir, a la conexión entre el switch 3 y el controlador. El segundo paso es asignar el nombre de la red, entrar al apartado de seguridad y configurar la información de seguridad necesaria para el controlador. Realizado este paso, se debe seleccionar la instancia creada anteriormente.

Una vez finalizada la configuracion avanzada del controlador para el correcto funcionamiento del access point se debe de asignar la IP del controlador en el mismo con el fin de interconectar estos dos dispositivos y se pueden conectar de manera inalambriaca a la red los dispositivos.

![Imagen 12](https://github.com/Sloac21/ProyectoFinalRedes/blob/f4a2b045a0d8bcf03a9923497c8129eba1e30db6/Acces%20Point%20Conecciones.png)
> Imagen 12 - Acces Point Conecciones.


#### 3.2.2 Configuración avanzada DHCP

Una vez realizada la configuracion basica del servidor DHCP se deve de acceder al apartado de services del mismo y acticvar los servicios de DHCP en el puero deseado. Al realizar esta activacion se devera de añadir cada una de las Vlans de la red Campues en este apartado. Cada una de ellas devera ser agregada con la siguiente informacion: puerta de enlace,DNS server, primera Ip, mascara de sub red y numero de usuarios. Una vez asiganada esta infromacion de direccionamiento se devera agregar cada una de las Vlans con el mismos proceso hasta completar las 4 nesesarias (VLAN: 20, 35, 40 y 55).

![Imagen 13](https://github.com/Sloac21/ProyectoFinalRedes/blob/ac19406f80b219796f8f64468fe5028ac0fea518/Asignacion%20Vlans%20servidor%20DHCP.png)
> Imagen 13 -Creacion y asignacion de Vlans Servidor DHCP.

#### 3.2.3 Configuracion Avanzada Lan servidores

Una vez realizada la configuracion basica de los servidores DNS y WEB se puede dar paso a la configuracion avanzada. EL primer paso es entrar al apartado se servicios del servidor WEB y activar el apartado HTTP(puerto 80) y desactivar el apartado HTTPS. Una vez hecha esta activacion se devera subir los archivos Html, css y imagenes utilizadas para la pagina WEB hecha.

![Imagen 14](https://github.com/Sloac21/ProyectoFinalRedes/blob/1e2e45a77ed42ced79435e156b0a32c8a575f97d/Config%20Avanzada%20Servidor%20WEB.png)
> Imagen 14 -Configuracion Servidor WEB.

Finalizada la configuración del servidor WEB se debe de cofigurar el sevidor de DNS. Esta confuguración consiste en ingresar al apartado de servicios del servidor y entrar a DNS. Estando en este apartado se asignara el nombre del dominio, en este caso sera mcs.net(iniciales del grupo de trabajo), al igual que la IP del servidor WEB.

![Imagen 15](https://github.com/Sloac21/ProyectoFinalRedes/blob/3eff7a1b841dd1edf986f7f64d08dce28b81fb5f/Config%20Avanzada%20Servidor%20DNS.png)
> Imagen 15 -Configuracion Servidor DNS.


### 3.4 Verificación General 

Para poder verificar de manera final el funcionamiento general de la red LAN se realizaron pruebas de conectividad entre PC's de la misma VLAN (Imagen 8), PC's de distintas VLAN (Imagen 9) y de PC's con su puerta de enlace (Imagen 10). Para esto se utilizo el comando "ping", a continuación se muestran algunas de las pruebas exitosas al usar este comando.

![Imagen 8](https://github.com/Sloac21/WikiLab3/blob/97abb7a1779a7fa2a7233e58bc07ca696ee85097/Imagen%208%20Redes.png)
> Imagen 8- Ping PC3 a PC7 (Misma VLAN).

![Imagen 9](https://github.com/Sloac21/WikiLab3/blob/97abb7a1779a7fa2a7233e58bc07ca696ee85097/Imagen%209%20Redes.png)
> Imagen 9 - Ping PC3 a PC5 (Distinta VLAN).

![Imagen 10](https://github.com/Sloac21/WikiLab3/blob/97abb7a1779a7fa2a7233e58bc07ca696ee85097/Imagen%2010%20Redes.png)
> Imagen 10 - Ping PC0 a Puerta de Enlace.

***
## 4. Respuesta a las preguntas y Protocolos Identificados

Las respuestas a la preguntas que aparecen en el documento guía han sido respondidas y documentadas a lo largo de esta WIKI. Sin embargo, esta sección busca sintetizar de forma organizada las respuestas a estas preguntas.

¿Qué comando TCP/IP debe utilizar (Para verificar la asignación de direcciones IP en cada una de las interfaces NIC de los PCs)? 
- Para ello se utilizo el comando "ipconfig /all" (Imagen 4).

¿Qué  comando  CISCO  debe utilizar (Verifique  que  se  hayan  creado  y  configurado  correctamente  las  VLANs)? 
- Se utilizo el comando "show vlan brief" (Imagen 5).

Verifique que haya conectividad entre las PCs pertenecientes a la misma VLAN. ¿Qué comandos TCP/IP debe utilizar? 
- Se utilizo el comando "Ping" (Imagen 8).

¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué? 
- Si tienen conectividad (Imagen 10). Esto, ya que se logro configurar exitosamente tanto la puerta de enlace como las VLANs en los Switches junto a sus puertos troncales y de acceso (numeral 3.2).

¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué?
- Si tienen conectividad (Imagen 9). Esto, ya que se logró configurar exitosamente tanto la puerta de enlace como las VLANs en los Switches junto a sus puertos troncales y de acceso (numeral 3.2). Además, también es un signo de que se asignaron exitosamente las direcciones IP de cada dispositivo según la tabla de direccionamiento. 

Verifique  que el  protocolo  STP  esté  configurado.  ¿Qué  comando  CISCO  debe utilizar? ¿Cuál  Switch  fue asignado como puenteraíz?¿Por qué?
- Para verificar la información del protocolo STP utilizamos el comando "show spanning-tree" en el switch 1. Con la información dada a partir de ejecutar el comando, podemos saber que el switch 1 fue asignado como puente raíz ya que hay un mensaje explicito que lo afirma (Imagen 10). Esto debido al análisis de 2 ítems o características, las cuales son la prioridad y MAC address buscando el valor mas bajo.

![Imagen 11](https://github.com/Sloac21/WikiLab3/blob/b7dc2d59e29ea4f71fdaf880311a7c6f26cbf8ac/Imagen%2011%20Redes.png)
> Imagen 11 - Comando show spanning-tree SW1.

Verifique que sea posible hacer Telnet desde un PC a los demás switches y al router R1. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.
- Para acceder a telnet se usara el comando "telnet _ip address_" de esta forma podremos acceder y configurar un router o switch remotamente (Imagen 12).

![Imagen 12](https://github.com/Sloac21/WikiLab3/blob/35bf35c655bcf51bc9e1df4f16e1a07c0b671d29/Imagen%2012%20Redes.png)
> Imagen 12 - Telnet desde PC0 hacia Sw1.

Finalmente, se utilizo la herramienta de simulación (Imagen 13) para analizar y ver de una manera mas detallada los protocolos al momento de generar trafico. En este caso centrándonos en los protocolos STP y ARP. 

![Imagen 13](https://github.com/Sloac21/WikiLab3/blob/6d49a5ddeaa86b70e508d3d59f29f490bd20ef31/Imagen%2013%20Redes.png)
> Imagen 13 - Herramienta de simulación.

El protocolo STP fue configurado para evitar los bucles en la red, este protocolo lo podemos ver activo al momento de ejecutar, por ejemplo, el comando ping desde alguno de los dispositivos asegurando de esta forma un trafico ideal de la información y los datos. Por otro lado el protocolo ARP también lo logramos ver presente al momento de intentar mandar un mensaje, mas específicamente en este ejemplo el router realiza el protocolo ARP para solicitar la dirección física del dispositivo al cual le quiere enviar el mensaje. Esto se puede ver claramente en la Imagen 13 en donde se construye y se envía una petición por el puerto fa0/1 del R1.

![Imagen 14](https://github.com/Sloac21/WikiLab3/blob/e8e23f8edf4d37d58d248968038ff67de4cbc0ef/Imagen%2014%20Redes.png)
> Imagen 14 - Modelo OSI.

***
## 5. Retos Presentados

El reto más relevante se vio relacionado con el subneteo. Esto principalmente debido a que existen muchas diferentes opciones y métodos de llevar este proceso a cabo, por lo que evaluar todas las posibles opciones de subneteo, revisarlas detalladamente para luego filtrar hasta llegar a la opción más eficiente fue el reto para esta práctica de laboratorio. Cabe resaltar que gracias a las prácticas anteriores hacer todo el montaje y las configuraciones no fue de mayor complejidad, por lo cual no hubo retos nuevos con respecto a esta etapa sino que esta se complio sin pasar por ninguna complicacion.

***
## 6. Conclusiones

En síntesis, el exitoso montaje y simulación de la sala de red LAN fue clave para poder dar respuesta a las preguntas planteadas dentro del laboratorio así como las planteadas por el grupo de trabajo a medida que iban surgiendo mientras se realizaba el laboratorio. También es importante resaltar que se pudo realizar de manera correcta el subneteo necesario para el laboratorio, siendo este el mas efectivo posible, ya que se dejó un gran espacio para que en el futuro se pueda dar soporte a nuevas Vlans producto del crecimiento del numero de departamentos. Aun presentando retos en el planteamiento de este, fue posible salir adelante y se pudo ejecutar dicho subneteo sin problemas mayores. Además, gracias a las anteriores prácticas de laboratorio y los conocimientos adquiridos a lo largo del curso, los pasos del laboratorio se pudieron realizar sin complicaciones y se presentó una correcta topología de red, incluyendo las divisiones de subred (Vlan´s) requeridas, así como la configuración y verificación de los dispositivos involucrados.

***

***
## 7. Referencias

[1] J. M. Aranda, "Simulación red LAN", 2023, Práctica de Laboratorio No. 2 Configuración y simulación de Red LAN, Chía, Colombia.

[2] J. M. Aranda, "Lecture#3", Cisco Switch - Basic configuration. Slides, Chía, Colombia, Content Library.

[3] "Cisco Packet Tracer - Skills for All". skillsforall. https://skillsforall.com/learningcollections/cisco-packet-tracer (accedido el 3 de abril de 2023).

[4] Proceso subneteo
https://github.com/Sloac21/WikiLab3/blob/b052f2f4e96bf86e157b9e5d871896803b726220/Imagen%203%20Redes.jpg
