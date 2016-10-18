Variable List
=============

1. [cookie](#cookie)
 * [Default](#default-cookie)
 * [Options](#options-cookie)

2. [connection](#connection)
 * [Options](#options-connection)
 * [Client] (#client-connection)

3. [message](#message)
 * [Request](#request-message)
 * [Response](#response-message)

cookie
======

Default cookie
---------------

```javascript
{
   name: 'webSocketConnection',
   path: '/',
   secure: false,
   maxage: 0,
   httponly: true
}
```
<br>

Options cookie
---------------

You can change this options:

```javascript
var myCoolie = {
   name: 'webSocketConnection',
   secure: false,
   maxage: 0,
   httponly: true
};
```
<br>

connection
==========

Options connection
-------------------

* [connection.client](#client-connection]
* connection.remoteAddress has been set by websocket. this value return client ip
* connection.webSocketVersion has been set by websocket. this value return client websocket version

```javascript
{
   client: connection.client,
   remoteAddress: connection.remoteAddress,
   webSocketVersion: connection.webSocketVersion
}
```
<br>

Client connection
-------------------

* session has been set by uniqe random string
* uuid has been set by uniqe uuid random string
* user in version 1.0 not working

```javascript
{
   session: session, 
   uuid: uuid, 
   user: ''
}
```
<br>

message
=======

Request message
---------------

* type: 'utf8' or 'binary'

```javascript
{
   type: 'utf8', 
   utf8Data: '{"by":"","message":"1"}'
}
```
<br>

Response message
---------------

* String
```javascript
var message = 'my message';
var message = JSON.stringify({by: 'server', message: 'my message'});
```

* Object
```javascript
var message = {by: 'server', message: 'my message'};
```

* Binary