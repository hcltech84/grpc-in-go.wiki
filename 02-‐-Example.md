1. Install Go

```bash
brew install go
```

2. Install Protocol Buffer compiler version 3+

```bash
brew install protobuf
protoc --version
```

3. Install Go plugins for Protocol Buffer compiler

```bash
go install google.golang.org/protobuf/cmd/protoc-gen-go@v1.28
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@v1.2
export PATH="$PATH:$(go env GOPATH)/bin"
```