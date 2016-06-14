# Server

## Intro
Server is the main component of kiss.io.
It is essentially the driver that connects engine.io together with the Clients and Namespaces that use the server.

Server is the front-end which the clients use when wanting to interact with the real-time i/o.  
It handles new clients, checks requests, creates and handles front-end http servers, manipulate namespaces and contains some more features the assist you as much as possible to create the most ideal server for your needs.

An application can initiate multiple Servers for different purposes, and it's okay. **kiss.io** makes it easier for the programmer to both initiate new Servers and to use a singleton, globally-accessible Server:
* If used **without** the `new` keyword, `Server` call will return a `Server` singleton, which is globally accessible throughout the app by requiring kiss.io.
* Else, if used **with** the `new` keyword -- it returns a new instance of `Server`.

```javascript
var kiss = require('kiss.io');

// returns `Server` singleton.
var io = kiss({...});

// returns the same exact instance as `var io` with the same opts/nsps/clients.
// note that you cannot change opts for a singleton Server after it has been initiated, for security purposes.
var io2 = kiss();

assert.deepEqual(io, io2); // OK
```

OR

```javascript
// creates a new `Server` instance which is NOT globally accessible.
var io = new kiss({...});
```

---

## API
> * `?` next to param type, means that param can be empty.  
> * `Server.[method]` means that the method is a prototype method.  
> * `Server::[method]` means that the method is a static method of the class.

#### Server.Server(opts:Object?) : Server [constructor]
*constructs a Server instance. if used with the initiator word `new` creates a new `Server` instance, else returns a global `Server` singleton instance.*

**param** opts: if provided, is an `Object` of special configuration options for the server:  
* `opts.path:String` --  the path for the transport layer. defaults to `/socket.io` for compatibility with the [socket.io-client](https://github.com/socketio/socket.io-client).
* `opts.origins:String` -- 


---

> * **author**: Amit Evron  
> * **revision number**: 1  
> * **kiss.io version**: >= 0.6.0  
> * **date**: 14/06/16 

