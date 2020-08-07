# Running 0L miner as a service, and restart on fail.
Note: This guide was written for Ubuntu.

Assuming you have set up your environment correctly: `sudo apt-get build-essentials libgmp-dev`
`
systemd, is a linux utility for managing long running services on linux. The miner is a long running service.

note: there are different file paths. (TODO: this could be simplified)

- /user/root/libra/miner: contains the source code
- /user/root/libra/target/release: will contain the build on successful output
- libra/miner/blocks/: will contain the json files of the blocks.

### build miner files

If the build fails, you likely haven't configured your service with the proper dependencies.

- `cc linker error`, (`sudo apt-get install -y build-essentials`)
- `lgmp not found`, (`sudo apt-get install -y libgmp-dev`)

Build the miner executable with `cargo build -p miner --release`

(optional) If you include `--target-dir ./` the binaries will be built in `/miner` (Otherwise the project default is `/libra/target/release`).

````
cargo build --release --target-dir ./
````

## Create the service configurations for Systemd
cd /lib/systemd/system/
vim miner.service

```
[Unit]
Description=0L Miner Service

[Service]
# This is where the 0L miner was stored if cargo build was successful. Double check, otherwise systemd will fail without error if it can't find executable.
# Note 'start' after the path
ExecStart=/root/libra/miner/release/miner start
 
Restart=always
RestartSec=10s

# Make sure you CREATE the directory and file for your output.log
StandardOutput=file:/root/logs/output-miner.log 
StandardError=file:/root/logs/output-miner.log

[Install]
WantedBy=multi-user.target
Alias=miner.service
```



### Start the new service
`systemctl start miner.service`

### Stop the new service
`systemctl stop miner.service`

### Enable the new service to start on boot
`systemctl enable miner.service`

### Check status of the new service
`systemctl status miner.service`

if you have been successful when you run you will see:
```
● miner.service - OL Miner Service
   Loaded: loaded (/lib/systemd/system/miner.service; enabled; vendor preset: enabled)
   Active: active (running) since Tue 2020-06-23 16:06:38 UTC; 10min ago
 Main PID: 15499 (ol_miner)
    Tasks: 1 (limit: 4915)
   CGroup: /system.slice/miner.service
           └─15499 /root/libra/target/release/ol_miner start
```

### When you update the file. *service
`systemctl daemon-reload`

### see systemd logs
https://www.digitalocean.com/community/tutorials/how-to-use-journalctl-to-view-and-manipulate-systemd-logs
`journalctl -ex # with explanations and go to end of file`

