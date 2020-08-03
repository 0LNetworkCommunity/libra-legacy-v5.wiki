
# Debug-net genesis instructions

You will be using `make` to automate steps for genesis, and node startup.

Starting with three cloud servers, follow these instructions for genesis and provisioning a libra-node on each. 
- You should target 16gb ram and 50GB storage. Target CPU depending on how long you want to wait for builds, that's the heavy lifting.
- If you see a `cc linker error` this is usually an out of ram or storage error.

# Github configs
0. Get a GitHub token https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token
- You only need one for simulating all nodes in debug-net. In a production genesis, each node will have their own Github token.

Github is used to coordinate the shared state of genesis. Configuring this is the role of the "genesis coordinator" persona.
For the debug-net simulation, the github token (when saved to `github_token.txt`), will allow you to create a temporary github repo under your PERSONAL github account. e.g. lpgeiger/debug-genesis-ceremony.

# Configure servers

You will be using `debug-net` branch, and working directory will be /libra/my_configs. There are sample files in there.

1. Initialize the Github repo as the "genesis coordinator" with `make layout`
- Replace the template file `github_token.txt` with your token from step 0.
- Edit the my_configs/Makefile with REPO_OWNER as your username, REPO_NAME, the desired name for the repo.

2. Build all dependencies on each machine with `make install`.
This will take some time.
TODO: there are issues with installing rust and exporting the rust binaries to path.

# register to genesis

3. Pick a persona from test fixtures in my_configs for each node (e.g. NAME="zaki"). You can see the 4 options in my_config/Makefil 
4. register each/all nodes to participate in a mock genesis with `make register NAME=<persona>`
- this uses the github repo created above. It will fail if that repo has not been created with `make github`.
- If there are other errors delete the repo and start over.
- IMPORTANT, Genesis should not be run locally until EVERY node has registered and concluded this step.

# Genesis

5. After all validators have started. Build genesis locally on each machine with `make genesis NAME=<persona>`
6. Start the network with `make start` on each machine.
- After you confirm the network starts. Stop all the machines, and set up systemd, to keep the nodes running and restarting in background.

# Make libra-node run in background

7. Start the libra-node as daemon with `make daemon`. Confirm the status with `systemctl status libra-node`

## connecting the client
See instructions:
https://github.com/OLSF/libra/wiki/Connect-to-debug-net
