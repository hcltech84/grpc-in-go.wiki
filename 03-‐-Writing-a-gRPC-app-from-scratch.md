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
