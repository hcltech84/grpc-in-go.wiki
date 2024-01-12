# Install prerequesite

```bash
brew install go

# Install protocol buffers compiler v3+
brew install protobuf
protoc --version

# Protocol buffer requires the `protoc-gen-go` plugin to generate `.pb.go` file
go install google.golang.org/protobuf/cmd/protoc-gen-go@v1.28

# Protocol buffer requires the `protoc-gen-go-grpc` plugin to generate `grpc.pb.go` file
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@v1.2

# Plugins are binaries installed in $GOBIN directory (`$GOPATH/bin`)
export PATH="$PATH:$(go env GOPATH)/bin"
```

# Create a .proto file

`helloworld/helloworld.proto`

```txt
syntax = "proto3";

option go_package = "google.golang.org/grpc/examples/helloworld/helloworld";

package helloworld;

service Greeter {
  rpc SayHello(HelloRequest) returns (HelloReply) {}
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
}
```

- `go_package` option defines the import path of the Go package.
- The `package` specifier is optional but is strongly recommended. The Go package name will be the last path component of the import path, in this case, `helloworld`.

# Generate gRPC code

```bash
protoc \
  --go_out=. \
  --go_opt=paths=source_relative \
  --go-grpc_out=. \
  --go-grpc_opt=paths=source_relative \
  helloworld/helloworld.proto
```

- Flags specific to the `protoc-gen-go` plugin are provided by a `--go_opt` flag.
- Flags specific to the `protoc-gen-go-grpc` plugin are provided by a `--go-grpc_opt` flag.
- `paths=source_relative` the output files (`pb.go` and `pb.grpc.go`) are placed in the same directory as the input file (`.proto`)

Reference:

- <https://grpc.io/docs/languages/go/quickstart/>
- <https://protobuf.dev/reference/go/go-generated/>

# Implement a server for Greeter service

Open `go.mod`, add the following code to the end of the file:

```txt title="go.mod"
replace google.golang.org/grpc/examples => ./
```

Add modules:

```bash
go mod tidy
```

Create `greeter_server/main.go`

```bash
cd helloworld
mkdir greeter_server
touch greeter_server/main.go
```

Open `greeter_server/main.go`, import the generated gRPC code:

```go title="greeter_server/main.go"
import (
	pb "google.golang.org/grpc/examples/helloworld/helloworld"
)
```

Implements the `GreeterServer` interface:

```go
type server struct {
	pb.UnimplementedGreeterServer
}

func (s *server) SayHello(ctx context.Context, in *pb.HelloRequest) (*pb.HelloReply, error) {
	return &pb.HelloReply{Message: "Hello, " + in.GetName()}, nil
}
```

- Check out `helloworld_grpc.pb.go` for the declaration of `GreeterServer` interface

Listen & serve:

```go
var (
	port = flag.Int("port", 50051, "The server port")
)

func main() {
	flag.Parse()
	lis, err := net.Listen("tcp", fmt.Sprintf(":%d", *port))
	if err != nil {
		log.Fatalf("Failed to listen: %v", err)
	}
	s := grpc.NewServer()
	pb.RegisterGreeterServer(s, &server{})
	if err := s.Serve(lis); err != nil {
		log.Fatalf("Failed to serve: %v", err)
	}
	log.Printf("Server is listening at: %v", lis.Addr())
}
```

Start the server on default port 50051

```bash
cd ..
go run greeter_server/main.go
```

(Optional) To start the server on another port

```bash
go run greeter_server/main.go -port 50052
```

# Implement a client for Greeter service

Create greeter_client/main.go

```bash
mkdir greeter_client
touch greeter_client/main.go
```

Open `greeter_client/main.go`, add the following code:

```go
import (
	pb "google.golang.org/grpc/examples/helloworld/helloworld"
)

var (
	addr = flag.String("addr", "localhost:50051", "Server address")
	name = flag.String("name", "world", "Name to greet")
)

func main() {
	flag.Parse()

	// Setup connection to the server
	conn, err := grpc.Dial(*addr, grpc.WithTransportCredentials(insecure.NewCredentials()))
	if err != nil {
		log.Fatalf("Failed to dial: %v", err)
	}
	defer conn.Close()
	c := pb.NewGreeterClient(conn)

	// Contact the server
	ctx, cancel := context.WithTimeout(context.Background(), time.Second)
	defer cancel()
	r, err := c.SayHello(ctx, &pb.HelloRequest{Name: *name})
	if err != nil {
		log.Fatalf("Failed to say hello: %v", err)
	}
	log.Printf("Greeting: %s", r.GetMessage())
}
```

While the server is running, in another terminal, run:

```bash
go run greeter_client/main.go -addr "localhost:50051" -name "alice"
```