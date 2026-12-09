# CS411 Spring 2027 · Lab 5: RPC Communication

Read the included handout. The Protocol Buffers contract and generated Go bindings are included so the starter builds. Explain the fields and wire trace in your analysis, then complete the TODOs in `server/server.go` and `client/client.go`.

```sh
go test ./...
go test -race ./...
```

The public test uses an in-memory gRPC connection; it still crosses the generated client stub and server handler. To regenerate bindings after a protocol change, run `protoc --go_out=. --go_opt=module=cs411-lab05-rpc --go-grpc_out=. --go-grpc_opt=module=cs411-lab05-rpc proto/service.proto` from the repository root.

## Getting your own copy

Make your own copy with **Use this template** (create it under your own account), clone it, and do all your work there. Before you push, run `git remote -v` and make sure `origin` is your repo, not this one.

No template button? Create an empty repo on your account and run:

```sh
git clone https://github.com/CS-USI/cs411-2027sp-lab05-rpc-communication.git
cd cs411-2027sp-lab05-rpc-communication
git remote rename origin upstream
git remote add origin <your-empty-repo-url>
git push -u origin HEAD
```

Submit your repo URL and everything the handout asks for on Blackboard.

