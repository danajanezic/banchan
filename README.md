# Banchan 🍱

An Express-inspired web framework for [KimchiLang](https://github.com/danajanezic/kimchilang).

Banchan (반찬) are the small side dishes served alongside rice in Korean cuisine - just like this framework provides all the essential components you need to build web applications!

## Features

- **Express-like API** - Familiar routing and middleware patterns
- **Immutable by Design** - Leverages KimchiLang's immutability for predictable state
- **Built-in Middleware** - JSON parsing, CORS, logging, static files, and more
- **Router Support** - Modular routing with `Router()`
- **Pattern Matching** - Use KimchiLang's pattern matching in route handlers
- **Async/Await** - First-class async support throughout

## Installation

```bash
# Create a new KimchiLang project
npx create-kimchi-app my-app
cd my-app

# Add banchan as a dependency in project.static
# Then import it in your code
```

## Quick Start

```kimchi
dep banchan.src.index

// Create a new app
dec app = index.createApp()

// Add middleware
app = app.use(index.json())
app = app.use(index.logger())

// Define routes
app = app.get("/", async (req, res) => {
    res.json({ message: "Hello, Banchan!" })
})

app = app.get("/users/:id", async (req, res) => {
    dec userId = req.params.id
    res.json({ userId: userId })
})

// Start server
app.listen(3000, () => {
    print "Server running on http://localhost:3000"
})
```

## API Reference

### Application

#### `createApp()`
Creates a new Banchan application.

```kimchi
dec app = index.createApp()
```

#### `app.use(middleware)` / `app.use(path, middleware)`
Add middleware to the application.

```kimchi
// Application-level middleware
app = app.use(index.json())

// Path-specific middleware
app = app.use("/api", authMiddleware)
```

#### `app.get(path, handler)`, `app.post()`, `app.put()`, `app.delete()`, etc.
Define route handlers for HTTP methods.

```kimchi
app = app.get("/users", async (req, res) => {
    res.json({ users: [] })
})

app = app.post("/users", async (req, res) => {
    dec user = req.body
    res.status(201).json({ created: user })
})
```

#### `app.mount(path, router)`
Mount a router at a path prefix.

```kimchi
dec apiRouter = index.Router()
apiRouter = apiRouter.get("/users", handler)

app = app.mount("/api", apiRouter)
// Route is now accessible at /api/users
```

#### `app.listen(port, callback)`
Start the HTTP server.

```kimchi
app.listen(3000, () => {
    print "Server started!"
})
```

### Router

#### `Router()`
Create a modular router.

```kimchi
dec router = index.Router()

router = router.get("/", handler)
router = router.post("/", handler)

// Mount on app
app = app.mount("/api/v1", router)
```

### Request Object

| Property | Description |
|----------|-------------|
| `req.method` | HTTP method (GET, POST, etc.) |
| `req.path` | Request path |
| `req.url` | Full URL |
| `req.headers` | Request headers object |
| `req.query` | Parsed query string parameters |
| `req.params` | Route parameters (e.g., `:id`) |
| `req.body` | Parsed request body |
| `req.cookies` | Parsed cookies |
| `req.ip` | Client IP address |

### Response Object

#### `res.status(code)`
Set the HTTP status code.

```kimchi
res.status(201)
res.status(404)
```

#### `res.json(data)`
Send a JSON response.

```kimchi
res.json({ message: "Success" })
```

#### `res.send(data)`
Send a response (auto-detects content type).

```kimchi
res.send("Hello World")
res.send({ json: "data" })
```

#### `res.html(content)`
Send an HTML response.

```kimchi
res.html("<h1>Hello</h1>")
```

#### `res.redirect(url, code?)`
Redirect to another URL.

```kimchi
res.redirect("/login")
res.redirect("/new-page", 301)
```

#### `res.set(header, value)`
Set a response header.

```kimchi
res.set("X-Custom-Header", "value")
```

#### `res.cookie(name, value, options?)`
Set a cookie.

```kimchi
res.cookie("session", "abc123", {
    httpOnly: true,
    maxAge: 3600
})
```

## Built-in Middleware

### `json()`
Parse JSON request bodies.

```kimchi
app = app.use(index.json())
```

### `urlencoded()`
Parse URL-encoded request bodies.

```kimchi
app = app.use(index.urlencoded())
```

### `cors(options?)`
Enable CORS.

```kimchi
app = app.use(index.cors({
    origin: "*",
    methods: "GET, POST, PUT, DELETE",
    credentials: true
}))
```

### `logger(options?)`
Log requests.

```kimchi
app = app.use(index.logger({ format: "dev" }))
```

### `static(path, options?)`
Serve static files.

```kimchi
app = app.use(index.static("./public", {
    index: "index.html",
    maxAge: 3600
}))
```

### `rateLimit(options)`
Rate limiting.

```kimchi
app = app.use(index.rateLimit({
    windowMs: 60000,  // 1 minute
    max: 100          // 100 requests per window
}))
```

### `helmet(options?)`
Security headers.

```kimchi
app = app.use(index.helmet())
```

### `compression()`
Gzip compression.

```kimchi
app = app.use(index.compression())
```

### `timeout(ms)`
Request timeout.

```kimchi
app = app.use(index.timeout(30000))  // 30 seconds
```

### `cookieParser(secret?)`
Parse cookies.

```kimchi
app = app.use(index.cookieParser())
```

## Error Handling

```kimchi
// Add error handler
app = app.onError(async (err, req, res, next) => {
    print "Error: ${err.message}"
    
    |err is NotFoundError| => {
        res.status(404).json({ error: "Not Found" })
        return
    }
    
    res.status(500).json({ error: "Internal Server Error" })
})
```

## Examples

See the `examples/` directory for complete examples:

- `hello.km` - Basic hello world server
- `api.km` - REST API with CRUD operations
- `static-server.km` - Static file server

## License

MIT
