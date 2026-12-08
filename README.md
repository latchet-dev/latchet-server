# Latchet server

The control server and the relay of [Latchet](https://github.com/latchet-dev/latchet),
a private network for applications and AI agents. Run them to have a network of
your own; nodes and SDKs are in [`latchet-dev/latchet`](https://github.com/latchet-dev/latchet).

- `latchet-server` admits nodes with join keys, holds the policy that says which
  node may reach which port, and sends each node its network map. It never sees
  the traffic between nodes: that is encrypted end to end.
- `latchet-relay` forwards encrypted packets between two nodes that cannot reach
  each other directly. The server has one built in; run more on their own.

## Run it

```sh
cargo build --release -p latchet-server -p latchet-relay
latchet-server --data /var/lib/latchet init --advertise net.example.com
latchet-server --data /var/lib/latchet run
```

Container images are `ghcr.io/latchet-dev/latchet-server` and
`ghcr.io/latchet-dev/latchet-relay`; `packaging/docker/compose.yml` runs both.
The steps, the ports to open and the administration commands are in
[Operating the control server](docs/operator/server.md); relays are in
[Operating a relay](docs/operator/relay.md), and the protocol in
[docs/spec](docs/spec/README.md).

## License

`latchet-server` and `latchet-relay` are AGPL-3.0 ([LICENSE-AGPL](LICENSE-AGPL)).
The crates they share with the nodes are Apache-2.0. See [NOTICE](NOTICE).
