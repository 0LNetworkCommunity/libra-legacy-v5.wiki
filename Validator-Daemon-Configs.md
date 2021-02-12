# Running 0L validator as a system service.
This guide will create a daemon service which runs `libra-node` and restarts on failure and on reboot. This guide does not start the `miner` which is a separate and necessary app.

Note: This guide was written targeting Ubuntu.

Assuming you have set up your environment correctly (see util/setup.sh)

`systemd`, is a linux utility for managing long running services on linux. The miner is a long running service.

note: there are different file paths. (TODO: this could be simplified)

- /user/root/libra/libra-node: contains the source code
- /user/root/libra/target/release: will contain the build on successful output
- ~/.0L/ will contain the node configurations

## Quick Start

Use the Makefile to start the Daemon and install the daemon configs.

Copy a template for systemd from `util/libra-node.system.template` into your 0L home path, usually `~/.0L`, . There are two templates for running as root or with a user.

Then the makefile can copy and start the service with:

`make daemon`

# Slow Start

## Build binaries and copy to appropriate path
Use `make bins` or alternatively:

`cargo build -p miner --release && sudo cp -f ~/libra/target/release/miner /usr/local/bin/miner`
`cargo build -p libra-node --release && sudo cp -f ~/libra/target/release/libra-node /usr/local/bin/libra-node`

## Validator Wizard

If your config files have not been created or misplaced run:
`cargo run -p miner -- val-wizard`

## Create the service configurations for Systemd
cd /lib/systemd/system/
vim miner.service

```
[Unit]
Description=0L Miner Service

[Service]
[Unit]
Description=Libra Node Service

[Service]
#File descriptors frequently run out
LimitNOFILE=65536
WorkingDirectory=/root/.0L
ExecStart=/usr/local/bin/libra-node --config /root/.0L/node.yaml

Restart=always
RestartSec=10s

# Make sure you CREATE the directory and file for your node.log
StandardOutput=file:/root/logs/node.log
StandardError=file:/root/logs/node.log

[Install]
WantedBy=multi-user.target
Alias=libra-node.service
```

# Shortcuts 

### Start the new service
`make daemon` or manually:

`systemctl start libra-node.service`

### Stop the new service
`make stop` or manually:

`systemctl stop libra-node.service`

### Enable the new service to start on boot
`systemctl enable libra-node.service`

### Check status of the new service
`systemctl status libra-node.service`

if you have been successful when you run you will see:
```
● miner.service - OL Node Service
   Loaded: loaded (/lib/systemd/system/miner.service; enabled; vendor preset: enabled)
   Active: active (running) since Tue 2020-06-23 16:06:38 UTC; 10min ago
 Main PID: 15499 (ol_miner)
    Tasks: 1 (limit: 4915)
   CGroup: /system.slice/libra-node.service
           └─15499 /root/libra/target/release/ol_miner start
```

### When you update the file. *service
`systemctl daemon-reload`

### see systemd logs
https://www.digitalocean.com/community/tutorials/how-to-use-journalctl-to-view-and-manipulate-systemd-logs
`journalctl -ex # with explanations and go to end of file`

