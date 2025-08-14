# connect-go-template

`connect-go-template` is a template for my Go servers. It contains a simple `/health` route.

## Run the server (assume Linux environment):

If you don't have, setup codegen tools:

```
go install github.com/bufbuild/buf/cmd/buf@latest
go install github.com/fullstorydev/grpcurl/cmd/grpcurl@latest
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install connectrpc.com/connect/cmd/protoc-gen-connect-go@latest
```

Add these tools to PATH:
```
[ -n "$(go env GOBIN)" ] && export PATH="$(go env GOBIN):${PATH}"
[ -n "$(go env GOPATH)" ] && export PATH="$(go env GOPATH)/bin:${PATH}"
```

Then:

```
go mod tidy
buf generate
go run cmd/server/main.go
``` 

Simple as that.

## Add a new route:
First, create a contract in `contracts/v1`. Then, generate relevant Go code:

```
buf lint
buf generate
```

Add a new route in `handlers` folder. Try to follow dependency injection, if possible.
