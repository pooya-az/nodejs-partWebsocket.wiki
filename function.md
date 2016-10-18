Initial partWebsocket
=====================

```javascript
var partWebsocket = require('partWebsocket');
```

Start server: [View **start** function](#start)

Functions List
==============
List of partWebsocket functions:

<br>
1. Set functions
 * [setHost](#sethost-optional)
 * [setPort](#setport-require)
 * [setOrigin](#setorigin-optional)
 * [setName](#setname-optional)
 * [setCookie](#setcookie-optional)
 * [setInterval](#setinterval-optional)
 * [setOnFuctions](#setonfunctions-optional)
 * [enableSessionTab](#enablesessiontab-optional)
 * [blockClientMessage](#blockclientmessage-optional)
 * [enableLocalOrigin](#enablelocalorigin-optional)

2. Event functions
 * [onRequest](#onrequest-require)
 * [onMessage](#onmessage-require)
 * [onClose](#onclose-require)
 * [onInterval](#oninterval-optional)

3. Get functions
 * [getConnections](#getconnections)
 * [getConnectionsBySession](#getconnectionsbysession)
 * [getConnectionsNodeOnline](#getconnectionsnodeonline)
 * [getConnectionsTabOnline](#getconnectionstabonline)

4. Close connection
 * [closeByNode](#closebynode)
 * [closeByTab](#closebytab)

5. Send message
 * [sendToNode](#sendtonode)
 * [sendToTab](#sendtotab)
 * [broadcast](#broadcast)

6. Other
 * [log](#log)
 * [start](#start)

Functions
=========

setHost (Optional)
------------------

Set domain name or host IP.

<br>
* **arguments**:
 1. Host name: String

* **return**: `this`

<br>
**Default:**
By default host run in default IP network

<br>
**Example:**
```javascript
# Domain name
partWebsocket.setHost('mydomain.com');

# Host IP
partWebsocket.setHost('10.10.10.1');
```
<br>

setPort `(Require)`
------------------

Set port number.

<br>
* **arguments**:
 1. Port number: Number

* **return**: `this`

<br>
**Example:**
```javascript
partWebsocket.setPort(3000);
```
<br>

setOrigin (Optional)
--------------------

Set allow origin domain name or host IP.

<br>
* **arguments**:
 1. Allow origin: String

* **return**: `this`

<br>
**Default:**
By default origin is disabled.

<br>
**Example:**
```javascript
# Domain name
partWebsocket.setOrigin('mydomain.com');

# Host IP
partWebsocket.setOrigin('10.10.10.1');
partWebsocket.setOrigin('10.10.10.2');
```
<br>

setName (Optional)
------------------

Set custom protocol name.

<br>
* **arguments**:
 1. Protocol name: String

* **return**: `this`

<br>
**Default:**
By default protocol name has **echo-protocol**

<br>
**Example:**
```javascript
partWebsocket.setName('my-protocol');
```
<br>

setCookie (Optional)
--------------------

Set custom cookie options.

<br>
* **arguments**:
 1. Cookie: Object

* **return**: `this`

<br>
**Default:**
[See more default **cookie options**]()

<br>
**Example:**
```javascript
partWebsocket.setCookie({
   name: 'my-cookie',
   ...
});
```

[See more ***cookie options***]()

<br>

setInterval (Optional)
----------------------

Set interval timer loop.

<br>
* **arguments**:
 1. Function: Number
* **return**: `this`

<br>
**Example:**
```javascript
partWebsocket.setInterval(30);
```
<br>

setOnFunctions (Optional)
-------------------------

Set event functions for event partWebsocket server execute.

<br>
* **arguments**:
 1. Functions: Object

* **return**: `this`

<br>
**Note:**
If you use onFunctions no need init one by one event functions require. Like: onRequest, ...

<br>
**Example:**
```javascript
# Inline object
partWebsocket.setOnFunctions({
   onRequest: function () {
   },
   ...
});

# Require node file
partWebsocket.setOnFunctions(
   require('./my-location-file')
);
```
<br>

enableSessionTab (Optional)
---------------------------

Enable session for each tab client for access `onMessage` between tab.

<br>
* **return**: `this`

<br>
**Default:**
By default session tab has `false`

<br>
**Example:**
```javascript
partWebsocket.enableSessionTab();
```
<br>

blockClientMessage (Optional)
-----------------------------

Block client message.

<br>
* **arguments**:
 1. Block: Boolean

* **return**: `this`

<br>
**Default:**
By default no block any message. (Default `false`)

<br>
**Example:**
```javascript
partWebsocket.blockClientMessage(true|false);
```
<br>

enableLocalOrigin (Optional)
----------------------------

Set enable local origin access.

<br>
* **return**: `this`

<br>
**Default:**
By default if `setOrigin` allow origin has `enabled` and for allow access localhost you should use this function

<br>
**Example:**
```javascript
partWebsocket.enableLocalOrigin();
```
<br>

onRequest (Require)
-------------------

Set onRequest event.

<br>
* **arguments**:
 1. Function: Callback function

<br>
**Example:**
```javascript
partWebsocket.onRequest(function (request, connection) {});
```
<br>

onMessage (Require)
-------------------

Set onMessage event.

<br>
* **arguments**:
 1. Function: Callback function

<br>
**Example:**
```javascript
partWebsocket.onMessage(function (message, connection) {});
```
<br>

onClose (Require)
-----------------

Set onClose event.

<br>
* **arguments**:
 1. Function: Callback function

<br>
**Example:**
```javascript
partWebsocket.onClose(function (reasonCode, description, connection) {});
```
<br>

onInterval (Optional)
---------------------

Set onRequest event.

<br>
* **arguments**:
 1. Function: Callback function

<br>
**Dependency:**
* `setInterval` [View function](#setinterval-require)

<br>
**Example:**
```javascript
partWebsocket.onInterval(function (connection) {});
```
<br>

getConnections
--------------

Get all connections node.

<br>
* **return**: Object


<br>
**Example:**
```javascript
partWebsocket.getConnections();
```
<br>

getConnectionsBySession
-----------------------

Get list of connections session.

<br>
* **return**: Object

<br>
**Note:**
If `enableSessionTab` is `false` each connection has different session, else is `true` return each tab is open in session browser.

<br>
**Example:**
```javascript
partWebsocket.getConnectionsBySession()
```
<br>

getConnectionsNodeOnline
------------------------

Get count of each client is online.

<br>
* **return**: Object

<br>
**Example:**
```javascript
partWebsocket.getConnectionsNodeOnline()
```
<br>

getConnectionsTabOnline
-----------------------

Get count of each session browser tab.

<br>
* **return**: Object

<br>
**Note:**
If `enableSessionTab` is `false` this feature not work.

<br>
**Example:**
```javascript
partWebsocket.getConnectionsTabOnline();
```
<br>

closeByNode
-----------

Close node connection.

<br>
* **arguments**:
 1. Client: Object

<br>
**Example:**
```javascript
partWebsocket.closeConnectionByNode(client);
```

[See more about **client object**]()
<br>

closeByTab
----------

Close node's session connection.

<br>
* **arguments**:
 1. Client: Object

<br>
**Note:**
If `enableSessionTab` is `false` this feature not work.

<br>
**Example:**
```javascript
partWebsocket.closeConnectionByTab(client);
```

[See more about **client object**]()
<br>

sendToNode
----------

Send message to node.

<br>
* **arguments**:
 1. Client: Object
 2. Request message: Object (Optional)
 3. Response message: String|Object

<br>
**Example:**
```javascript
partWebsocket.sendToNode(client, requestMessage, responseMessage);
```

1. [See more about **client object**]()
2. [See more about **requestMessage object**]()
3. [See more about **responseMessage variable**]()
<br>

sendToTab
---------

Send message to node's tab.

<br>
* **arguments**:
 1. Client: Object
 2. Request message: Object (Optional)
 3. Response message: String|Object

<br>
**Note:**
If `enableSessionTab` is `false` this feature not work.

<br>
**Example:**
```javascript
partWebsocket.sendToTab(client, requestMessage, responseMessage);
```

1. [See more about **client object**]()
2. [See more about **requestMessage object**]()
3. [See more about **responseMessage variable**]()
<br>

broadcast
---------

Broadcast message to each client online.

<br>
* **arguments**:
 1. Request message: Object (Optional)
 2. Response message: String|Object

<br>
**Example:**
```javascript
partWebsocket.broadcast(requestMessage, responseMessage);
```

1. [See more about **requestMessage object**]()
2. [See more about **responseMessage variable**]()
<br>

log
---

Log your message.

<br>
* **arguments**:
 1. Event: String
 2. Message: String

<br>
**Example:**
```javascript
partWebsocket.log('my event', 'my log message');
```
<br>

start
-----

Start partWebsocket server.

<br>
**Dependency:**
* `setPort` [View function](#setport-require)
* `onRequest` [View function](#onrequest-require)
* `onMessage` [View function](#onmessage-require)
* `onClose` [View function](#onclose-require)

<br>
**Note:**
If `require` function has set and no error happens server has been run.

<br>
**Example:**
```javascript
partWebsocket.start();
```
<br>