# Server

## Intro
Server is the main component of kiss.io.
It is essentially the driver that connects engine.io together with the Clients and Namespaces that use the server.

Server is the front-end which the clients use when wanting to interact with the real-time i/o.  
It handles new clients, checks requests, creates and handles front-end http servers, manipulate namespaces and contains some more features the assist you as much as possible to create the most ideal server for your needs.

#### New `Server` vs Global `Server`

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
> * `[<param>]` means that the param is optional.  
> * `Server.[method]` means that the method is a prototype method.  
> * `Server::[method]` means that the method is a static method of the class.

#### Server.Server([opts:`Object`]) : {`Server`} [constructor]
Constructs a Server instance.  
If used with the initiator word `new` creates a new `Server` instance, else returns a global `Server` singleton instance.

**param `opts`**: if provided, is an `Object` of special configuration options for the server.  
For more details -- visit [kiss.io:Server Special Options Object @ wiki](https://github.com/kissio/kiss.io/wiki/kiss.io:Server-Special-Options-Object).

> ```javascript
> var kiss = require('kiss.io'),
>     io = new kiss({...});
> ```

#### Server::instance([opts:`Object`]) : {`Server`}
Constructs/returns the `Server.singleton` instance.

> ```javascript
> var io = kiss.instance({...});
> // or more shortly
> var io = kiss({...});
> ```

#### Server::Server : {`Server`}
Shortcut for `Server` class.

#### Server::Namespace : {`Namespace`}
Shortcut for `Namespace` class.

#### Server::Client : {`Client`}
Shortcut for `Client` class.

#### Server::Socket : {`Socket`}
Shortcut for `Socket` class.

#### Server::Plugin : {`Plugin`}
Shortcut for `Plugin` class.

#### Server::Router : {`Router`}
Shortcut for `Router` class.

> ```javascript
> var kiss = require('kiss.io');
> var Namespace = kiss.Namespace;
> ```

#### Server.path([path:`String`]) : {`String`}
If `path` provided, sets the Server.opts.path to `path`.  
Regardless of if `path` is given or not -- returns `Server.opts.path`. 

> ```javascript
> var io = new kiss({ path: '/kiss.io' });
>
> console.log(io.path()); // prints '/kiss.io'.
> ```

#### Server.origins([origins:`String|Array<String>|Function`]) : {`Array<String>|Function`}
If `origins` provided, sets the Server.opts.origins to `origins`.  
Regardless of if `origins` is given or not -- returns `Server.opts.origins`. 

> ```javascript
> var io = new kiss({ origins: '*:*' });
>
> console.log(io.origins()); // prints '*:*'.
> ```

#### Server.attach(srv:`http.Server|Function`[, opts:`Object`]) : {`Server` self} [chainable], 
#### Server.attachHttp(srv:`http.Server|Function`[, opts:`Object`]) : {`Server` self} [chainable]
Attaches a HTTP server to the `Server`, to be used as a transport layer for the clients to connect to.  

If `Server.attach` is called while there's already a HTTP server attached to the `Server`, the server will close and destroy the old HTTP server and start a new one as provided.

`Server.attach` can accept both `http.Server` and express instances.

> ```javascript
> var io = new kiss();
> var app = express();
> 
> // [code...]
>
> io
> .attach(app)
> .listen(process.env.PORT);
> ```

#### Server.listen(path:`String`[, callback:`Function`]) : {`Server` self} [chainable]
Shortcut to `Server.httpServer.listen(path, callback)`.  
If `Server.listen` is called before `Server.attach` - a default basic `http.Server` will be initiated for you.  

For more info read the [Node.js http docs](https://nodejs.org/api/http.html#http_server_listen_path_callback).

#### Server.listen(port:`Number`[, hostname:`String`][, backlog:`Number`][, callback:`Function`]) : {`Server` self} [chainable]
Shortcut to `Server.httpServer.listen(port, hostname, backlog, callback)`.  
If `Server.listen` is called before `Server.attach` - a default basic `http.Server` will be initiated for you.  

For more info read the [Node.js http docs](https://nodejs.org/api/http.html#http_server_listen_port_hostname_backlog_callback).

#### Server.close() : None
Closes `Server.httpServer` connection, shuts-down sockets (see `kiss.io:Socket`) and destroys `Server.httpServer` instance.

#### Server.of(name:`String`[, opts:`Object`]) : {`Namespace`},
#### Server.namespace(name:`String`[, opts:`Object`]) : {`Namespace`}
Targets (by returning) existing/newly-created namespace which is mounted on the server.

If the namespace doesn't exists -- creates a new one with the parameters provided.  
See [`Namespace.Namespace`]().

> ```javascript
> var io = new kiss();
> var main = io.namespace('/');
> 
> // [code...]
> 
> io
> .listen(process.env.PORT);
> ```

#### Server.use([name:`String`, ]nsp:`Namespace`) : {`Server` self} [chainable],
#### Server.mount([name:`String`, ]nsp:`Namespace`) : {`Server` self} [chainable]
Mounts a namespace instance on the server.

**param `name`**: if provided, overrides the given nsp name.  
**param `nsp`**: the namespace instance to mount on the server.

> ```javascript
> var io = new kiss();
> var main = kiss.Namespace('/');
> 
> // [code...]
> 
> io
> .mount(main)
> .listen(process.env.PORT);
```

---

> * **author**: Amit Evron  
> * **revision number**: 1  
> * **kiss.io version**: >= 0.6.0  
> * **date**: 14/06/16 