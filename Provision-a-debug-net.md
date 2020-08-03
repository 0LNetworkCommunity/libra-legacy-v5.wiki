
# Debug-net genesis instructions

You will be using `make` to automate steps for genesis, and node startup.

Starting with three cloud servers, follow these instructions for genesis and provisioning a libra-node on each. 
- You should target 16gb ram and 50GB storage. Target CPU depending on how long you want to wait for builds, that's the heavy lifting.
- If you see a `cc linker error` this is usually an out of ram or storage error.

# Github configs
## All validators need to have
0.b. Get a github token https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token

Github is used to coordinate the shared state of genesis. Configuring this is the role of the "genesis coordinator" persona.
For the debug-net simulation, the github token (when saved to `github_token.txt`), will allow you to create a temporary github repo under your PERSONAL github account. e.g. lpgeiger/debug-genesis-ceremony.

# Configure servers
Your working directory will be /libra/my_configs. There are sample files in there.

1. Checkout `debug-net` branch
- replace the template file `github_token.txt` with your token from step 0.

2. Build all dependencies on each machine with `make install`.
This will take some time.
TODO: there are issues with installing rust and exporting the rust binaries to path.

# register to genesis
3. Pick a persona from test fixtures in my_configs for each node. e.g. "zaki".
4. register the node to participate in a mock genesis with `make register NAME=<persona>`
- this uses a 

4.a. Do so for all validators in your network.
5. After all validators have started. Build genesis locally on each machine with `make genesis NAME=<persona>`
6. Start the network with `make start` on each machine.
7. After you confirm the network starts. Stop all the machines, and set up systemd, to keep the nodes running and restarting in background.
7.a. use the libra-node.service sample in /my_configs, and copy to /lib/systemd/system/libra-node.service
7.b. reload all daemons on each server, since this services was added. `systemctl daemon-reload`
7.c. start all nodes with `systemctl start libra-node`, and check for status with systemctl status libra-node`

## connecting the client
See instructions:
https://github.com/OLSF/libra/wiki/Connect-to-debug-net
