# New Validators

## With URL (most common):

The node should have a web-monitor running at `http://<their-ip>:3030`.

a. Sumbit tx with `txs` app:

```
txs create-validator -u http://<their-ip>:3030
```

### Troubleshooting:

If it is unreachable it is likely that the server is not running, or that the 3030 port is not open to the public.

If it is not reachable, the `file` option below is possible.


## With file:

a. Copy the `account.json` to your local node.

b. Sumbit tx with `txs` app:

```
txs create-validator -f <path/to/json>
```


# New End User Accounts

## With file:

a. Copy the `account.json` to your local node.

b. Sumbit tx with `txs` app:

```
txs create-user -f <path/to/json>
```