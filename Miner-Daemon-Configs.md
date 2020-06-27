# Running ol-miner as a service, and restart on fail.
Note: This guide was written for Ubuntu.

Assuming you have set up your environment correctly: `sudo apt-get build-essentials libgmp-dev`
`
systemd, is a linux utility for managing long running services on linux. The miner is a long running service.

note: there are different file paths. (TODO: this could be simplified)

- /user/root/libra/ol-miner: contains the source code
- /user/root/libra/ol-miner/target/release: will contain the build on successful output
- /blocks/: will contain the json files of the blocks.

### build ol-miner files

If the build fails, you likely haven't configured your service with the proper dependencies.

- `cc linker error`, (`sudo apt-get install -y build-essentials`)
- `lgmp not found`, (`sudo apt-get install -y libgmp-dev`)

build the ol-miner executable. NOTE, if you don't include `--target-dir ./` by default the targets will be one level up in your path in /libra/target/release.

````
cargo build --release --target-dir ./
````

## Create the service configurations for Systemd
cd /lib/systemd/system/
vim ol-miner.service

```
[Unit]
Description=OL Miner Service

[Service]
# This is where the ol-miner was stored if cargo build was successful. Double check, otherwise systemd will fail without error if it can't find executable.
# Note 'start' after ol-miner
ExecStart=/root/libra/ol-miner/release/ol_miner start
 
Restart=always
RestartSec=10s

# Make sure you CREATE the directory and file for your output.log
StandardOutput=file:/root/miner-logs/output.log 
StandardError=file:/root/miner-logs/err.log

[Install]
WantedBy=multi-user.target
Alias=ol-miner.service
```



### Start the new service
`systemctl start ol-miner.service`

### Stop the new service
`systemctl stop ol-miner.service`

### Enable the new service to start on boot
`systemctl enable ol-miner.service`

### Check status of the new service
`systemctl status ol-miner.service`

if you have been successful when you run you will see:
```
● ol-miner.service - OL Miner Service
   Loaded: loaded (/lib/systemd/system/ol-miner.service; enabled; vendor preset: enabled)
   Active: active (running) since Tue 2020-06-23 16:06:38 UTC; 10min ago
 Main PID: 15499 (ol_miner)
    Tasks: 1 (limit: 4915)
   CGroup: /system.slice/ol-miner.service
           └─15499 /root/libra/target/release/ol_miner start
```

### When you update the file. *service
`systemctl daemon-reload`

### see systemd logs
https://www.digitalocean.com/community/tutorials/how-to-use-journalctl-to-view-and-manipulate-systemd-logs
`journalctl -ex # with explanations and go to end of file`

