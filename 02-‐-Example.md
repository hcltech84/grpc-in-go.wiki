# Install prerequisite

```bash
brew install go

# Install protocol buffers compiler v3+
brew install protobuf
protoc --version

# Install Go plugins for protocol buffers compiler
go install google.golang.org/protobuf/cmd/protoc-gen-go@v1.28
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@v1.2
export PATH="$PATH:$(go env GOPATH)/bin"
```

# Get the example code

```bash
git clone -b v1.60.1 --depth 1 https://github.com/grpc/grpc-go
```

- `--depth` creates a shallow clone with a history truncated to the specified number of commits, implies --single-branch

# Run the example

```bash
cd grpc-go/examples/helloworld
go run greeter_server/main.go
go run greeter_client/main.go
```