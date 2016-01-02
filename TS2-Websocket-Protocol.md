This document defines the protocol used by the different TS2 components to communicate over websocket.

> **Warning:** This is Work In Progress. Expect protocol to change without notice

#General
##Definitions

See also [[New Arch]].

**TS2 Client**

A TS2 Client is a component of TS2 that allows user interaction with the TS2 sim server. 
TS2 Clients are websocket clients.

**TS2 Manager**

A TS2 Manager is a component of TS2 that interacts with the TS2 sim server to add functionalities (plugin). 
TS2 Managers are websocket clients.

**TS2 Sim Server**

The TS2 Sim Server is the central point of TS2. The TS2 Sim Server is the only websocket server of TS2.

**Client**

In this document, the word `client` is used for a websocket client (i.e. a TS2 client or a TS2 manager) unless otherwise specified.

##URI

Websocket communication is made over the `/ws` URI of the sim server.

On `/` will be an HTTP status page with information on the sim loaded on the server and a JS websocket client to test the websocket server.

##Format

All communications over websocket are formatted as JSON strings.

Clients send their requests with the following format:
```JSON
{
    "object": "TS2Object",
    "action": "TS2ObjectAction",
    "params": {
        ...
    }
}
```
The `params` object format depends on the `object` and `action` requested and are detailed in the rest of this document along with the expected response of the server.

