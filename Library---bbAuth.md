## Introduction

bbAuth is an oAuth2 / JWT authentication (grant type: password) implementation. It has a built-in plain-text based handler, but it's easy to create your own handler (for example db-driven).

```go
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