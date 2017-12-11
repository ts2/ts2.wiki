This document defines the protocol used by the different TS2 components to communicate over websocket.

> **Warning:** This is Work In Progress. Expect protocol to change without notice

# General
## Definitions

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

## URI

Websocket communication is made over the `/ws` URI of the sim server.

On `/` will be an HTTP status page with information on the sim loaded on the server and a JS websocket client to test the websocket server.

## Format

All communications over websocket are formatted as JSON strings.

Clients send their requests with the following format:
```JSON
{
    "object": "TS2_OBJECT",
    "action": "TS2_OBJECT_ACTION",
    "params": {
        ...
    }
}
```
The `params` object format depends on the `object` and `action` requested and are detailed in the rest of this document along with the expected response of the server.

The server will reply with the following format:
```JSON
{
    "msgType": "MSG_TYPE",
    "data": {
        ...
    }
}
```

`MSG_TYPE` can be one of the following:

- `response`: This is a response to a request made by the client
- `event`: This is a message sent by the server to inform the client about an event. It does not require the client to reply.
- `request`: This is a message sent by the server which requires the client to reply.

## Standard Responses
Here are described standard responses that are expected by several requests.

### Status Response
```JSON
{
    "msgType": "response",
    "data": {
        "status": "STATUS",
        "message": "MESSAGE"
    }
}
```
`STATUS`: Can be either `OK` or `KO`

`MESSAGE`: Human readable message explaining the failure if any

# Client -> server requests (pull mode)

This section explains the different requests that a client can make to retrieve information from the server. These requests are sorted by object and action.

## server
### register

This request must be made by all clients to be allowed to communicate with the server over websocket.

**Request**
```JSON
{
    "object": "server",
    "action": "register",
    "params": {
        "type": "REGISTER_TYPE",
        "subtype": "REGISTER_SUB_TYPE",
        "token": "REGISTER_TOKEN"
    }
}
```
`REGISTER_TYPE`: Can be either `client` for a TS2 client or `manager` for a TS2 manager

`REGISTER_SUB_TYPE` (optional): For `"type": "manager"` it can be any of `routes`, `trackitems`, `trains` or `ars`. Unused if `"type": "client"`. 

`REGISTER_TOKEN`: The secret token to connect with. If `"type": "manager"` it must match the `managerToken` option of the loaded simulation. If `"type": "client"` it must match the `clientToken` option of the loaded simulation.

**Response**

A [Status Response](#status-response) will be returned by the server.

### addListener
This request adds this client to the list of registered clients for the given event. Each time this event is fired in the simulation, the client will get notified through the websocket connection.

**Request**
```JSON
{
    "object": "server",
    "action": "addListener",
    "params":{
        "event": "EVENT_NAME",
        "ids": []
    }
}
```
`EVENT_NAME`: The name of the event for which to register. 

`ids` (optional): list of ids (as strings) or codes of simulation objects for which we register. If this parameter is omitted or the list is empty, the client is registered for events from any object.

Possible events are:
- `clock`: the client will get notified at each clock tick with the simulation current time.

**Response**

A [Status Response](#status-response) will be returned by the server.

### removeListener
This request removes this client to the list of registered clients for the given event.

**Request**
```JSON
{
    "object": "server",
    "action": "removeListener",
    "params":{
        "event": "EVENT_NAME"
    }
}
```
`EVENT_NAME`: The name of the event from which to unregister. 

List of possible events is given [here](#addListener).

**Response**

A [Status Response](#status-response) will be returned by the server.
## simulation
### dump
### start
This request starts the simulation clock. Note that the simulation remains paused on startup until you call start.

**Request**
```JSON
{
    "object": "simulation",
    "action": "start"
}
```

**Response**

A [Status Response](#status-response) will be returned by the server.

### pause
This request stops the simulation clock. Call start to unpause.

**Request**
```JSON
{
    "object": "simulation",
    "action": "pause"
}
```

**Response**

A [Status Response](#status-response) will be returned by the server.


## trackItem
### list

### show

## Route
### list

### show

### activate

### deactivate

## trainType
### list

### show

## service
### list

### show

## train
### list

### show

### update

## message
### list

### show

### add
