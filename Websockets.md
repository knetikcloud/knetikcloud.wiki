Websockets in KnetikCloud let you connect and subscribe a user to a general notification queue for that user. They will receive both direct messages and any bulk messages, which are dependent on which groups they're in, friendships they have, etc.

## Table of Contents 
* [Setup](#setup)
  * [Using a Browser](#using_a_browser)
  * [Using Node.js](#using_node_js)
* [Connecting/Subscribing](#connecting_subscribing)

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

## <a name="connecting_subscribing"></a>Connecting/Subscribing

STOMP JavaScript clients will connect and subscribe to a STOMP server using SockJS and a given HTTPS URL.

To create a STOMP client JavaScript object, you need to call Stomp over a SockJS socket. Furthermore, you need to include an OAuth [access token](https://github.com/knetikcloud/knetikcloud/wiki/Authentication) with your connection call. An browser example is given below:

```javascript
 function connect() {
    var socket = new SockJS('[YOUR_KC_URL]/websockets/register?access_token=' + YOUR_OAUTH_ACCESS_TOKEN);
    stompClient = Stomp.over(socket);
    stompClient.connect({}, function (connection) {
        console.log('Connected: ' + connection);
        stompClient.subscribe('[YOUR_KC_URL]/user/queue/[YOUR_SUBDOMAIN]/notifications', function (message) {
        	console.log(message.body);
        });
    });
}
```

Note that you are connecting to the "/websockets/register" path of your KnetikCloud domain, and are supplying a user's access token as a query parameter. You are then subscribing to the "/user/queue/YOUR_SUBDOMAIN/notifications" path for that user, and will receive messages meant for that user. Note that it must be your subdomain, or you will not be allowed to subscribe.

And...that's it! Should you wish to properly disconnect, you can use the following function.

```javascript
 function disconnect() {
    if (stompClient !== null) {
        stompClient.disconnect();
    }
    console.log("Disconnected");
}
```

As for sending messages on your connection, that is not allowed and they will be ignored. You will need to use the [Messaging Service](https://github.com/knetikcloud/knetikcloud/wiki/Messaging-Service) endpoints to send websocket messages to other users.