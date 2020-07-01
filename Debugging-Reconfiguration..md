There is a simple three step way to check libra logs in a staged environment. Note, compile times remove all the fun of this.

1. Build Move scripts in /stdlib/ as usual `cargo run -- --no-doc`

2. Use libra-swarm to start a new network (of 0 nodes, to easily inspect logs).

Follow instructions here: https://github.com/OLSF/libra/wiki/LibraClient-Test-Tutorials

3. Go to logs folder, note the path you passed in step 2 above. usually ./0_dev_config/

Look under path./o/logs/0.log
