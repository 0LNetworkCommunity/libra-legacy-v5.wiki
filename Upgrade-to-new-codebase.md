1. Pull the branch v4.2.2
2. Build the project
3. make daemon
4. tail -f ~/logs/node.log | grep -e upgrade -e publish : you will see 'checking upgrade' once per epoch


In a new terminal:

screen -rd cli

make client 

In the client:

1. Derive the key pairs:
a r /root/libra/fixtures/mnemonic/carol.mnem
2. q b <#0 address>
3. 


