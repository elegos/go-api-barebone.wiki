## Introduction

bbAuth is an oAuth2 / JWT authentication (grant type: password) implementation. It has a built-in plain-text based handler, but it's easy to create your own handler (for example db-driven).

## Plain-text implementation

This is the plain-text implementation. It only supports username/password check, without any kind of grant/authorization process, as this should be handled by another library.

In order to activate the plain-text handler implementation, you need to setup the auth route and initialize the handler in the main file.

```go
// handlers/routes.go
import (
  auth "api-barebone/src/bbAuth"
  "api-barebone/types"
)

// Routes the application's routes
var Routes = types.Route{
  SubRoutes: map[string]types.Route{
    "auth": types.Route{
      Post: auth.AuthorizationGrantTypePassword,
      // Todo: logout, refresh
    },
  },
}

// main.go
import (
  auth "<your-project>/src/bbAuth"
)

func main () {
  auth.AuthHandler = &auth.PlainTextAuthHandler{
    AuthFile:    "<path to CSV file containing username,password lines>",
    SecretsFile: "<path to JSON file containing the salt>",
  }
}
```

The `secrets.json` file must be something like this:
```json
{"salt": "<put your secret salt here>"}
```

The `secrets.csv` file must have the username and password columns. Additional columns may be added (for example to use the file to store grants)
```csv
myUsername,myp4ssw0rd
superuser,wh4t3v3r
mynick,mypass,"my grants","my var"
```