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