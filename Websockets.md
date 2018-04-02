Websockets in KnetikCloud let you connect and subscribe a user to a general notification queue for that user. They will receive both direct messages and any bulk messages, which are dependent on which groups they're in, friendships they have, etc.

## Table of Contents 
* [Setup](#setup)
  * [Using a Browser](#using_a_browser)
  * [Using Node.js](#using_node_js)
* [Connecting/Subscribing](#connecting_subscribing)
* [Receiving](#receiving)
* [Disconnecting](#disconnecting)

## <a name="setup"></a>Setup

### <a name="using_a_browser"></a>If using in a browser:

 * Download [sockjs.js](https://github.com/sockjs/sockjs-client/blob/master/dist/sockjs.js) or [sockjs.min.js](https://github.com/sockjs/sockjs-client/blob/master/dist/sockjs.min.js)
 * Download [stomp.js](https://raw.githubusercontent.com/stomp-js/stomp-websocket/master/lib/stomp.js) or [stomp.min.js](https://raw.githubusercontent.com/stomp-js/stomp-websocket/master/lib/stomp.min.js)
 * Include both sockjs and stomp in your web page.

### <a name="using_node_js"></a>If using NodeJS:

 * Add npm modules @stomp/stompjs, sockjs and websocket to your project.

   * using npm
     `$ npm install @stomp/stompjs sockjs websocket --save`
   * using yarn
     `$ yarn add @stomp/stompjs sockjs websocket`

 * Require the modules:
`
var Stomp = require('@stomp/stompjs');
var sockjs = require('sockjs');
`

You are welcome to use the built-in websocket tester if you believe you've set things up properly, are sending messages, and are still not receiving them.  Supply a user access token to connect, and then any messages sent will pop up on the page.

[YOUR_KNETIKCLOUD_URL]/socket.html

## <a name="connecting_subscribing"></a>Connecting/Subscribing

STOMP JavaScript clients will connect and subscribe to a STOMP server using SockJS and a given HTTPS URL.

To create a STOMP client JavaScript object, you need to call Stomp over a SockJS socket. Furthermore, you need to include an OAuth [access token](https://github.com/knetikcloud/knetikcloud/wiki/Authentication) with your connection call. An browser example is given below:

```javascript
 function connect() {
    var socket = new SockJS('[YOUR_KC_URL]/websockets/register?access_token=' + YOUR_OAUTH_ACCESS_TOKEN);
    stompClient = Stomp.over(socket);
    stompClient.connect({}, function (connection) {
        console.log('Connected: ' + connection);
        stompClient.subscribe('/user/queue/[YOUR_SUBDOMAIN]/notifications', function (message) {
        	console.log(message.body);
        });
    });
}
```

Note that you are connecting to the "/websockets/register" path of your KnetikCloud domain, and are supplying a user's access token as a query parameter. You are then subscribing to the "/user/queue/YOUR_SUBDOMAIN/notifications" path for that user, and will receive messages meant for that user.  You only need to supply the uri for the subscribe call, not the full domain as in the connect statement.

## <a name="disconnecting"></a>Receiving

Once connected and subscribed, messages will come in the following format:

```javascript
{"_type":[MESSAGE_TYPE]}
```
Where's the message though?  Well, it's up to you to decide the rest of the keys and values for your websocket messages.  If, in [messaging](https://github.com/knetikcloud/knetikcloud/wiki/Message-Service), you send to the /websocket-message endpoint a request body of:

```javascript
{
  "content": {"test": "true"},
  "message_type": "your_optional_identifier",
  "recipients": [
    1
  ]
}
```

then you will receive:

```javascript
{"test":"true","_type":"your_optional_identifier"}
```

It's up to you to choose a message_type, and then listen for certain keys/values that you have chosen based on that message type.  Note that services like chat, user, group can send websocket messages as well, listen for their message_type and react accordingly.

## <a name="disconnecting"></a>Disconnecting

Should you wish to properly disconnect, you can use the following function.

```javascript
 function disconnect() {
    if (stompClient !== null) {
        stompClient.disconnect();
    }
    console.log("Disconnected");
}
```

Note that any sort of browser refresh will auto disconnect you based on the ping being severed.

As for sending messages on your connection, that is not allowed and they will be ignored. You will need to use the [Messaging Service](https://github.com/knetikcloud/knetikcloud/wiki/Messaging-Service) endpoints to send websocket messages to other users.