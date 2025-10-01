<div align="center">
  
# TryHackMe - BRICK HEIST

</div>

<div align="center">
 
## GUÍA COMPLETA EN ESPAÑOL 


  [![TryHackMe](https://img.shields.io/badge/Platform-TryHackMe-success?style=for-the-badge)](#)
  [![TryHackME](https://img.shields.io/badge/Difficulty-Easy-blue?style=for-the-badge)](#)
  [![TryHackME](https://img.shields.io/badge/OS-Linux-orange?style=for-the-badge)](#)

</div>  

# Índice  
## · Reconocimiento  
## · Explotación  
## · Identificación de servicios  
## · Investigación sobre direcciones bitcoin  

## Reconocimiento
Como siempre digo, si no lanzas nmap no eres hacker: 

![imágenes](Images/1.png)

**¿Por qué este comando de nmap?**

**-A:** Activa el escaneo agresivo, que incluye:

Detección del sistema operativo (-O).
Detección de versiones de servicios (-sV).
Ejecución de scripts NSE predeterminados (-sC).
Traceroute (--traceroute).

**-T4:** Plantilla de temporización "agresiva":

Acelera el escaneo usando tiempos de espera más cortos.
Va del T0 (más lento/sigiloso) al T5 (más rápido/ruidoso).
T4 es rápido pero aún confiable para la mayoría de redes.

 **-p-:** Escanea todos los puertos TCP (1-65535):

Sin esta opción, nmap solo escanearía los 1000 puertos más comunes.
Con -p- examina el rango completo de puertos.


Añadimos a /etc/hosts la dirección ip de la room:

![imágenes](Images/host.png)


Detectamos wordpress, en fin no hace que añada nada más, lanzamos un wpscan:

![imágenes](Images/2.png)

**¿Para que sirve wpscan?**  

Es una herramienta que busca la versión de wordpress y busca vulenrabilidades relacionadas a esa versión de wordpress, Identificar temas y plugins instalados y comprobar si presentan vulnerabilidades públicas, revisar configuraciones inseguras, descubrir qué usuarios existen en la instalación (por ejemplo, administradores), lo que puede facilitar ataques de fuerza bruta, probar combinaciones de usuario/contraseña para comprobar si hay credenciales débiles, generar resultados detallados de las vulnerabilidades y recomendaciones para corregirlas.

Vemos que wpscan nos muestra el siguiente "error": 

*Scan Aborted: The url supplied 'https://[IP]/' seems to be down (SSL peer certificate or SSH remote key was not OK)*

**¿Qué significa esto?**

**· Scan Aborted:** El escaneo fue abortado, no pudo continuar.

**· The URL supplied seems to be down:** La URL que dimos no está accesible según WPScan.

**· SSL peer certificate or SSH remote key was not OK:** El problema está en el certificado SSL/TLS del sitio. WPScan intentó conectarse por https:// y encontró un certificado no válido (por ejemplo, autofirmado, caducado o sin coincidencia con el dominio/IP).

En este caso, como el objetivo es una IP privada, es normal que el certificado no coincida con la dirección IP (ya que SSL suele estar configurado para un dominio, no para una IP).

Para solucionar este percance, añadimos lo siguiente al comando de wpscan:

**--disable-tls-checks**

Esto hace que wpscan ignore errores de certificado (certificados autofirmados, caducados, con CN/SAN que no coincide con la IP/host, cadenas incompletas, etc.), sigue usando TLS para cifrar la conexión, pero no comprueba si el certificado es válido o si el host coincide con el certificado, permite que el escaneo continúe cuando de otro modo se abortaría por problemas de certificado.

![imágenes](Images/3.png)

## Explotación  

Como se puede apreciar, la version del wordpress es la 1.9.5. El siguiente paso será buscar una vulnerabilidad para esta versión de wordpress:

![imágenes](Images/4.png)

Como podemos ver tenemos la web de CVE details, que indica CVE's para la versión 1.9.5, pero me pareció más interesante que en la búsqueda se repite mucho un exploit para una vulnerabilidad en específico para wordpress, asi que decidí entrar en ese enlace de github:

![imágenes](Images/5.png)

El repositorio nos indica que este exploit permite la ejecución de código remoto a través de un defecto del manejo de entrada de usuarios de los plugin del Bricks Builder, con lo que nos descargaremos el exploit y lo ejecutaremos:

![imágenes](Images/6.png)

Como recomendación, cuando se os abran este tipo de shell, usad bash para abrir otra shell, ya que esta actuará como una terminal real.

![imágenes](Images/7.png)

![imágenes](Images/8.png)

## Identificación de servicios

Para buscar los procesos que nos pide la room, vamos a utilizar el siguiente comando:

![imágenes](Images/9.png)

El siguiente proceso es el que se nos pide en la tercera pregunta:

![imágenes](Images/10.png)

A ver en la descripción del proceso pone TRYHACK3M, es obvio que tenía que ser relevante.

Ahora vamos a mostrar el contenido completo del ubuntu.service y encontramos el nombre del servicio sospechoso:

![imágenes](Images/11.png)

También nos revela que este servicio se esta ejecutando en /lib/NetworkManager. Nos movemos a este directorio y al lanzar un cat al archivo *inet.conf*, nos percatamos que es el archivo donde se almacenan los logs:

![imágenes](Images/12.png)

##  Investigación sobre direcciones bitcoin  

Si observamos la imagen, tenemos una dirección de bitcoin, vamos a usar cyberchief para decodificarla (he usado la varita del cyberchef):

![imágenes](Images/13.png)

Luego he buscado la dirección de bitcoin en mi navegador y encontramos las transacciones:

![imágenes](Images/15.png)

Dentro de las transsaciones encontramos la siguiente dirección de bitcoin, investigamos sobre ella y encontramos lo siguiente:

![imágenes](Images/16.png)

Y si buscamos alguna de esas direcciones de bitcoin encontramos el siguiente archivo:

[here](https://sanctionssearch.ofac.treas.gov/Details.aspx?id=47682)

Y encontramos un nombre: Ivan Gennadievich Kondratiev, del cual encontramos la siguiente noticia:

![imágenes](Images/18.png)

Y como esta encontramos bastantes más que nos dejan claro que este hombre fue colaborador de la famosa página LockBit.

**¿Qué es LockBit?**
LockBit es una web de tráfico de ransomware (software malicioso que cifra datos y exige un rescate) que también funciona como Ransomware-as-a-Service (RaaS): sus desarrolladores proveen la herramienta e infraestructura y terceros (“afiliados”) la usan para atacar víctimas, repartiendo luego el botín. Es uno de los grupos de ransomware más grandes de los últimos años.

Infectan redes (phishing, explotación de vulnerabilidades, RDP expuesto, etc.), obtienen privilegios y despliegan el cifrador, cifran archivos y suelen usar la táctica de doble extorsión: además de pedir el descifrado, amenazan con filtrar o vender los datos robados si no pagan, al ser RaaS, las técnicas varían según el afiliado (distintos TTPs), lo que complica la detección uniforme.


# DISCLAIMER

Este writeup es SOLO para propósitos educativos.  
Úsalo responsablemente en entornos autorizados como TryHackMe.  

**Autor:** pablocaraballofernandez  
**Plataforma:** TryHackMe

</div>


<div align="center">
  
  [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pablo-caraballo-fern%C3%A1ndez-a12938358/)
  [![TryHackMe](https://img.shields.io/badge/TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/CyberPablo)
  [![HackTheBox](https://img.shields.io/badge/HackTheBox-111927?style=for-the-badge&logo=hackthebox&logoColor=9FEF00)](https://ctf.hackthebox.com/user/profile/872564)
  .[![Cyberdefenders](https://img.shields.io/badge/CyberDefenders-1E3A5F?style=for-the-badge&logo=shield&logoColor=white)](https://cyberdefenders.org/p/cybersecpcarfer)
  
</div>





















