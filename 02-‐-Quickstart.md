# Install prerequisite

```bash
brew install go

# Install protocol buffers compiler v3+
brew install protobuf
protoc --version

# Protocol buffer requires the `protoc-gen-go` plugin to generate Go code (`.pb.go` file)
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

# Update gRPC service

A gRPC service `Greeter` is defined using protocol buffers in `helloworld/helloworld.proto`:

```
// The greeting service definition
service Greeter {
	rpc SayHello (HelloRequest) returns (HelloReply) {}
}

// Request type
message HelloRequest {
	string name = 1;
}

// Response type
message HelloReply {
	string message = 1;
}
```

The server must implement a RPC method `SayHello`:

```go title="greeter_server/main.go"
func (s *server) SayHello(ctx context.Context, in *pb.HelloRequest) (*pb.HelloReply, error) {
	log.Printf("Received: %v", in.GetName())
	return &pb.HelloReply{Message: "Hello" + in.GetName()}, nil
}
```

The client can call `SayHello` RPC method on the server as follows:

```go title="greeter_client/main.go"
func main() {
	r, err := c.SayHello(ctx, &pb.HelloRequest{Name: *name})
}
```

## Add a new server method to the service definition.

Open `helloworld/helloword.proto` and add a new `SayHelloAgain` method, with the same request and response types:

```
service Greeter {
	rpc SayHelloAgain(HelloRequest) returns (HelloReply) {}
}
```

## Regenerate gRPC code

```bash
protoc --go_out=. --go_opt=paths=source_relative \
  --go-grpc_out=. --go-grpc_opt=paths=source_relative \
  helloworld/helloworld.proto
```

## Update the server

Open `greeter_server/main.go` and add the following function:

```go
func (s *server) SayHelloAgain(ctx context.Context, in *pb.HelloRequest) (*pb.HelloReply, error) {
	return &pb.HelloReply{Message: "Hello again " + in.GetName()}, nil
}
```

## Update the client

Open `greeter_client/main.go` and add the following code to the end of the main function:

```go
r, err = c.SayHelloAgain(ctx, &pb.HelloRequest{Name: *name})
if err != nil {
	log.Fatalf("Could not greet: %v", err)
}
log.Printf("Greeting: %s", r.GetMessage())
```

## Run

```bash
go run greeter_server/main.go -port 50052
go run greeter_client/main.go -addr "localhost:50052" -name Alice
```