# Web

0L provides a web-monitor tool which runs alongside a node.

Individual nodes on the network can serve the web monitor so that it can provide easy access to that node's state, and statistics about the current blockchain and the node owner. Currently it only broadcasts information that could otherwise be found on-chain, and some node healthchecks.

# TD;LR users

`ol serve` will serve by default on port `3030`

# Architecture

Like in the upstream code (and throughout Rust community) the web server uses Warp to serve requests. In particular web-monitor leverages Warp's build in server-sent-events, for updating web clients.

Client side is HTML and JS, using the Svelte framework.

# Development

## Environment
If you will be developing on the web stack in addition the Rust dev configs, you'll also need Node and NPM version 15.0+

The dev environment for web monitor requires three running processes: 
- A local swarm to connect to
- The NPM dev server
- The Warp web-monitor

### Environment Variables

Set the following variable:
`NODE_ENV=test`


## Start swarm

Use the instructions here: https://github.com/OLSF/libra/wiki/Start-a-network-locally-(libra-swarm)


### Fixtures
This needs to be done on every swarm restart.

TODO: This needs to be improved, but there is a restriction with how Abscissa parses config files.

The web monitor (and other 0L tools) depend on an ~/.0L/0L.toml file. Currently the way to mock this is by initializing the workspace:

```
cd /libra/ol-cli
cargo r -- --swarm-path=<path>/<to>/libra/swarm_temp --swarm-persona=alice init
```

## Start the Svelte dev server

This updates the HTML and JS bundles as files are changed. You need this for realtime feedback. Doing this however does not connect you to any data sources. To do that you'll be connected to the actual Warp server, more below.

```
cd /ol-cli/web-server/
# run `npm install` if this is the first time otherwise:
npm run dev
```

## Start the Warp server

You'll be starting it with `swarm` configurations. There are helper arguments for that.

```
cd /libra/ol-cli
cargo r -- --swarm-path ../swarm_temp serve
```

### Open your browser on localhost:3030
Note: NPM is also running a localhost:5000, which is just the html bundle with no data api. If 3030 is not running there is no data, and the page may not render.