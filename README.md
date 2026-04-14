# terminal-chat

Chat por terminal en Java usando sockets TCP. Permite que varios dispositivos se conecten a un servidor central e intercambien mensajes en tiempo real desde la línea de comandos.

## Características

- Servidor multicliente con difusión (broadcast) de mensajes.
- Cliente de terminal que envía y recibe mensajes en simultáneo gracias a hilos dedicados.
- El propio servidor también puede escribir mensajes por teclado y enviarlos a todos los clientes.
- Sin dependencias externas más allá de JDK + Maven.

## Arquitectura

```
┌──────────┐        TCP :1500        ┌──────────┐
│ Client A │  ─────────────────────▶ │          │
└──────────┘                         │  Server  │
                                     │          │
┌──────────┐        TCP :1500        │          │
│ Client B │  ─────────────────────▶ │          │
└──────────┘                         └──────────┘
```

### Servidor (`py.jona.server`)

- `Server`: abre el `ServerSocket` en el puerto `1500` y lanza los hilos auxiliares.
- `ClientAcceptor`: acepta conexiones entrantes en bucle y crea un hilo lector por cliente.
- `ServerSocketReader`: lee los mensajes de un cliente, los imprime en la terminal del servidor y los retransmite al resto de clientes conectados.
- `KeyboardRelay`: lee por teclado en el servidor y envía esas líneas a todos los clientes.

### Cliente (`py.jona.client`)

- `Client`: abre un `Socket` contra `localhost:1500`, envía lo que se escriba por teclado y lanza un hilo para recibir.
- `ClientReader`: imprime en pantalla los mensajes que llegan desde el servidor.

## Requisitos

- JDK 8 o superior
- Maven 3.x

## Compilar

```bash
mvn package
```

## Ejecutar

Abrí una terminal para el servidor y una por cada cliente.

### 1) Iniciar el servidor

```bash
mvn exec:java -Dexec.mainClass="py.jona.server.Server"
```

O directamente con `java` luego de compilar:

```bash
java -cp target/classes py.jona.server.Server
```

### 2) Iniciar uno o varios clientes

```bash
java -cp target/classes py.jona.client.Client
```

Escribí mensajes en cualquiera de las terminales y los vas a ver aparecer en el resto.

## Configuración

El puerto y la dirección del servidor están hardcodeados como constantes:

- `Server.PORT = 1500`
- `Client.PORT = 1500`
- `Client.SERVER_ADDRESS = "localhost"`

Para chatear entre dos dispositivos distintos en la misma red, cambiá `SERVER_ADDRESS` en `Client.java` por la IP del equipo que corre el servidor y asegurate de que el puerto `1500` esté abierto en el firewall.

## Estructura del proyecto

```
terminal-chat/
├── pom.xml
└── src/
    └── main/java/py/jona/
        ├── client/
        │   ├── Client.java
        │   └── ClientReader.java
        └── server/
            ├── Server.java
            ├── ClientAcceptor.java
            ├── ServerSocketReader.java
            └── KeyboardRelay.java
```
