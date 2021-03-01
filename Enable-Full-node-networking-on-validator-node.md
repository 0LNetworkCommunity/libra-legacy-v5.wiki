# Enable full node network

### Why

If insufficient validators participate in a fullnode network the onboarding fullnodes will have a slower and potentially error-prone first sync.

Prospective validators and fullnodes need to connect to an existing "fullnode network". For existing validators, this networking feature needs to be explicitly enabled on validator nodes, and the ports made public.

### Backup your node.yaml file

`mv ~/.0L/node.yaml ~/.0L/node.yaml.2020-02-28.bak`

### Add fullnode network configuration to node.yaml

Note: the listen address will be made public by setting the address to `0.0.0.0`, allowing anyone to connect. 

append these lines:

```
full_node_networks:
    - discovery_method: "onchain"
      # The network must have a listen address to specify protocols. This runs it locally to
      # prevent remote, incoming connections.
      listen_address: "/ip4/0.0.0.0/tcp/6179"
      network_id: "public"
      seed_addrs:
        252F0B551C80CD9E951D82C6F70792AE:
        - /ip4/34.82.239.18/tcp/6179/ln-noise-ik/d578327226cc025724e9e5f96a6d33f55c2cfad8713836fa39a8cf7efeaf6a4e/ln-handshake/0
        ECAF65ADD1B785B0495E3099F4045EC0:
        - /ip4/167.172.248.37/tcp/6179/ln-noise-ik/f2ce22752b28a14477d377a01cd92411defdb303fa17a08a640128864343ed45/ln-handshake/0
```

### Open the 6179 port on your node

- depends on your OS and cloud provider.

### from another machine check that your port is open

`nc -zv [ip address] 6179`

### Restart daemon

use two `make` commands sequentially

`make stop daemon`

### Troubleshooting

If the node fails to start, there may have been a copy and paste error, and the `yaml` file is incorrectly formatted.


