### Installation
To use session, first of all you should install appropriate package
```sh
go get github.com/gorilla/sessions
go get github.com/gorilla/context
```

### Initialize
There is session storage which was defined in the IndexController (Default Controller)

```go
var store = sessions.NewCookieStore([]byte("session-storage"))
```

To use session, you have to get instance of it
```go
session, _ := store.Get(req, "session")
```

### Read data

To read data is pretty simple. Work with map[interface{}]interface{}

```go
session, _ := store.Get(req, "session")
fmt.Println(session.Values["foo"])
fmt.Println(session.Values[42])
```
### Save data

The saving data is similar to read, but with one an important step:
```go
session, _ := store.Get(req, "session")
session.Values["foo"] = "bar"
session.Values[42] = 43
session.Save(req, res)
```
The most important part of it, that Save method is expecting two parameters, request and response

### READ MORE
http://stackoverflow.com/questions/27209313/golang-gorilla-sessions-how-can-i-deserialize-gob-data
