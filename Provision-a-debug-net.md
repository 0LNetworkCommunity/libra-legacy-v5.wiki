
# Debug-net genesis instructions

You will be using `make` to automate steps for genesis, and node startup.

Starting with three cloud servers, follow these instructions for genesis and provisioning a libra-node on each. 
- You should target 16gb ram and 50GB storage. Target CPU depending on how long you want to wait for builds, that's the heavy lifting.
- If you see a `cc linker error` this is usually an out of ram or storage error.

# Github configs
1. Get a GitHub token https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token
- You only need one for simulating all nodes in debug-net. In a production genesis, each node will have their own Github token.

# Configure servers

2. Build. Checkout `debug-net` branch, and working directory will be /libra/my_configs. There are sample files in there.

- Build all dependencies on each machine with `make install`.

This will take some time.
TODO: there are issues with installing rust and exporting the rust binaries to path.

# Set up genesis remote backend (github)
(Skip this step in a production genesis, only one person will do this)

Github is used to coordinate the shared state of genesis. Configuring this is the role of the "genesis coordinator" persona.
For the debug-net simulation, the github token (when saved to `github_token.txt`), will allow you to create a temporary github repo under your PERSONAL github account. e.g. lpgeiger/debug-genesis-ceremony.

3. Initialize the Github repo as the "genesis coordinator" with `make github`
- Replace the template file `github_token.txt` with your token from step 0.
- Edit the my_configs/Makefile with REPO_OWNER as your username, REPO_NAME, the desired name for the repo.

# register to genesis
For a real genesis. Update the Make file with your NAMESPACE. For a test-network, choose a persona.

4.a.(debug-net) Pick a persona from test fixtures in my_configs for each node (e.g. NAME="alice"). You can see the 4 options in my_config/Makefile.
4.b. (production) Update your address in NAMESPACE in the Makefile. DO NOT SET YOUR MNEMONIC IN THE MAKEFILE.
4.a. register each/all nodes to participate in a mock genesis with `make register NAME=<persona>`
- this uses the github repo created above. It will fail if that repo has not been created with `make github`.
- If there are other errors delete the repo and start over.
- IMPORTANT, Genesis should not be run locally until EVERY node has registered and concluded this step.

# Layout File
(Skip this in a production genesis, only one person must do this).

In a real genesis, only one person is needed to submit the layout file to Github remote backend, after all validators have registered.
5. Do this with `make set_layout`.


# Genesis
6. After all validators have registered. Build genesis locally on each machine with `make genesis NAME=<persona>`
7. Start the network with `make start` on each machine.
- After you confirm the network starts. Stop all the machines, and set up systemd, to keep the nodes running and restarting in background.

# Make libra-node run in background

8. Start the libra-node as daemon with `make daemon`. Confirm the status with `systemctl status libra-node`

## connecting the client
See instructions:
https://github.com/OLSF/libra/wiki/Connect-to-debug-net
