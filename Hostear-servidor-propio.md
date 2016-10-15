El cliente funciona con cualquier servidor 0.13 de Argentum Online, pueden usar el de [Dakara](https://github.com/DakaraOnline/dakara-server) o cualquier otro.
Sin embargo para hacerlo es necesario ejecutar [websockify](https://github.com/kanaka/websockify) en el servidor.

Que hace y porque es necesario websockify? Al correr el cliente desde un navegador, no es posible utilizar las conecciones de TCP "puro" que utilizan las aplicaciones de escritorio, sino que es necesario usar WebSockets, un protocolo adicional encima de TCP.

Entonces, Para que el servidor de Argentum pueda entender estas conexiones de WebSockets, websockify se encarga de traducirlas y comunicarselo al servidor.

Se trata de un esquema asi:

Cliente web -> websockify -> servidor

Servidor -> websockify -> cliente web

Para lograr esto, es necesario conectarse a un puerto designado a websockify, no al del servidor (ahora lo vemos en un ejemplo)

Además, sigue siendo posible conectarse desde el cliente de escritorio (el original del Argentum), para ello habrá que indicarle directamente el puerto de nuestro servidor (como siempre), no el de websockify.

### Ejemplo de configuración

Tenemos el servidor de Argentum Online con la configuración:

> IP: localhost
> 
> puerto: 7666

Entonces, corremos websockify para que traduzca el trafico del puerto 443 al 7666 (es decir, desde el del cliente hacia el de nuestro servidor).

En linux es posible ejecutarlo con el siguiente comando (estando dentro de la carpeta descargada de websockify):

> $ sudo ./run localhost:443 localhost:7666

En windows tambien es posible, ver documentacion de websockify.

Por lo tanto, desde el cliente web nos tendremos que conectar al puerto 443, para esto modificamos el config.json:

> (config.json)
```json
{
    "version":"0.13.0",
    "ip":"localhost",
    "port":"443"
}
```

Y si se quiere conectar desde el cliente de escritorio, se debe hacerlo al puerto 7666, ip localhost.
