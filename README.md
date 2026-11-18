# Go Distributed Key-Value Store

A planned project to build a distributed key-value store in Go, as a way to learn the core ideas of distributed systems.

> Status: just started. The repository currently contains only a `main.go` that prints "Hello". There is no storage or networking code yet.

## Planned scope

- [ ] In-memory key-value store with `GET`, `PUT` and `DELETE`
- [ ] HTTP or gRPC API
- [ ] Persistence (write-ahead log and snapshots)
- [ ] Replication across several nodes
- [ ] Leader election and consensus (for example Raft)
- [ ] Partitioning of keys across nodes
- [ ] Tests and a small benchmark

## Run

```bash
go run main.go
```

## License

No license has been declared.
