# Server

A `Server` instance can be initiated with a special `opts` (short for options) object for configuring the server.  
Ideally, the `opts` object will allow you, the developer, a more flexible way to adjust the server behavior to match your needs.

Since `kiss.io:Server` is an extension of `engine.io:Server`, you can also pass special `engine.io` config options to the server.

---

### This is the full list of possible options to pass to your `Server` instance:

opt        | type   | defaults to  | explanation
------------|--------|--------------|------------------------
`opts.path` | `String` | '/socket.io' | the path for the transport layer. defaults to `'/socket.io'` for compatibility purposes with the [socket.io-client](https://github.com/socketio/socket.io-client).
`opts.origin` | `String|Array<String>|Function` | '&#42;:&#42;' | white list of origins. wild cards '&#42;' are allowed.

_Note: if `opts.origin` is a function, it gets parameters `(origin, fn)` where `origin` is the origin of the http request, and `fn` is a callback which gets `(error, success)` values. to filter an origin, you **must** pass a value to `fn`._

engine.io opt | type   | defaults to  | explanation
--------------|--------|--------------|------------------------
`opts.pingTimeout` | `Number` | 60000 | how many ms without a pong packet to consider the connection closed.
`opts.pingInterval` | `Number` | 25000 | how many ms before sending a new ping packet.
`opts.maxHttpBufferSize` | `Number` | `10E7` | how many bytes or characters a message can be when polling, before closing the session (to avoid DoS).
`opts.transports` | `Array<String>` | `['polling', 'websocket']` | transports to allow connections to.
`opts.allowUpgrades` | `Boolean` | `true` | whether to allow transport upgrades.
`opts.perMessageDeflate` | `Object|Boolean` | `true` | parameters of the WebSocket permessage-deflate extension (see [ws module](https://github.com/websockets/ws) api docs). Set to `false` to disable.
`opts.threshold` | `Number` | 1024 | data is compressed only if the byte size is above this value.
`opts.httpCompression`  | `Object|Boolean` | `true` | parameters of the http compression for the polling transports (see [zlib](https://nodejs.org/api/zlib.html#zlib_options) api docs). Set to `false` to disable.
`opts.cookie` | `String|Boolean` | 'io' | name of the HTTP cookie that contains the client sid to send as part of handshake response headers. Set to `false` to not send one.
`opts.cookiePath` | `String|Boolean` | `false` | path of the above cookie option. If `false`, no path will be sent, which means browsers will only send the cookie on the `engine.io` attached path ('/engine.io'). Set this to '/' to send the 'io' cookie on all requests.
`opts.wsEngine` | `String` | 'ws' | what WebSocket server implementation to use. Specified module must conform to the ws interface (see [ws module api docs](https://github.com/websockets/ws/blob/master/doc/ws.md)). An alternative c++ addon is also available by installing `uws` module.

---

> * **author**: Amit Evron  
> * **revision number**: 1  
> * **kiss.io version**: >= 0.6.0  
> * (**engine.io version**: 1.6.8)  
> * **date**: 14/06/16 