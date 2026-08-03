# Pre-Entrega.6

Nombre: Benjamin Isla

En el siguiente repositorio se busca demostrar las habilidades para poder analizar una red de trafico, documentando los riesgos de una red publica y proponer posibles soluciones.

Análisis de la pagina; http://neverssl.com:

Al ingresar a la pagina web suministrada y utilizar las herramientas de desarrollador podemos conseguir los siguientes datos:
<img width="1873" height="1037" alt="DATOS" src="https://github.com/user-attachments/assets/0b4ce778-886d-4108-af2f-0fd1c617b3e3" />

* El protocolo utilizado por el dominio es HTTP
* La URL solicitada es "http://majesticfuninnersunrise.neverssl.com/online/".
* Con esto anterior, sabemos que nuestro host es "majesticfuninnersunrise.neverssl.com".

Hay que tener en cuenta algo importante, este dominio no se encuentra encriptado (Ósea bajo un HTTPS). Esto por si solo no debería ser peligroso, si nos referimos a utilizar esta pagina en una red privada. En esta situación vamos a suponer que la red que estamos utilizando es una red publica, ósea una red de algún restaurante, cafetería, gimnasio, etc.
En este caso nuestros datos corren un mayor riesgo, ya que estamos intercambiando datos entre nuestro dispositivo y el servidor de forma desencriptada. Esto no es algo bueno, ya que un actor malicioso que sepa utilizar las herramientas correctas, en este caso Wireshark, puede fácilmente filtrar nuestros datos personales y utilizarlos en su favor, efectivamente robando dichos datos.


¿Acaso no existe una manera de navegar estos sitios en publico y tener un poco mas de seguridad? Si, la hay. Para poder obtener un alto nivel de cifrado en una red que básicamente no cifra ningún dato debemos utilizar una VPN, o Virtual Private Network. Las VPN funcionan como un túnel seguro, el cual protege todos nuestros datos cifrándolos en el periodo de intercambio entre el usuario y el proveedor de internet. De esta forma, podemos mantener nuestro anonimato sin el miedo de "regalar" nuestra información sensible, obteniendo de manera efectiva un mayor nivel de privacidad.

A pesar de todo esto, debemos hacer hincapié a las 3 reglas de oro sumamente importantes al utilizar una red publica. En primera instancia no debemos ingresar ningún tipo de información sensible, sin importar su indole. Nunca se sabe cuando puede correr riesgo. En segunda instancia debemos utilizar una VPN, esto nos va a permitir tener un mayor nivel de seguridad y encriptación a la hora de realizar procesos en las redes publicas. Por ultimo, hay que asegurarse de siempre entrar en redes HTTPS a la hora de estar en una red publica, ya que eso nos garantiza que nuestros datos están encriptados, incluso si usamos una VPN.
