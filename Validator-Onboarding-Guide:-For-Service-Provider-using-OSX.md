
This guide is for anyone using a service provider to operate nodes, and needs to generate credentials on a Mac OSX.

Before you start you will need the static IP address of your node, and you will probably want to use a template URL for configs.

# TL;DR

0. Download App
```
curl -L https://github.com/OLSF/libra/releases/latest/download/onboard-mac -o ./onboard-mac && chmod +x ./onboard-mac

```
1. Create 0L keys and WRITE DOWN THE KEYS!
```
./onboard-mac keygen
```
2. Create configs from someone's template URL, fill in THE IP ADDRESS below.
```
./onboard-mac val -u http://[ip]
```

3. Zip and send the bundle to your operator/service provider
```
zip -r 0L_bundle.zip ~/.0L/*
```
Delete everything
```
rm -r ~/.0L/
rm ./onboard-mac
```

# Detailed Steps

## Summary

In this guide you will create credentials for a validator from the comfort of your own computer (Mac OSX, and Ubuntu for now), and submit a zip bundle to the company/person operating your network node.

This will be done so that you do not share the most sensitive credentials with the node operator. You will only share keys that conduct network and consensus operations.

DO NOT SHARE YOUR MNEMONIC WITH YOUR SERVICE PROVIDER. That would give anyone access to your funds in perpetuity. Only share the 0L.zip file.

## Download the `onboard` utility app

Next you will download a terminal/cli app for mac (and also make it executable).

Go to Terminal.app

```
curl https://github.com/OLSF/libra/releases/latest/download/onboard-mac -o ./onboard-mac && chmod +x ./onboard-mac

```

## Create Keys
Run this as many times as you like. This creates the keys for the account. Pick a mnemonic you like.

```
onboard-mac keygen
``` 
STOP. WRITE DOWN THE MNEMONIC and ACCOUNT. You will not be able to recover your account if you lose this.


## Run the onboard wizard

There are lots of configurations to do. This can be made much faster with templates, especially if you are configuring automated payment instructions. If you choose to use one, templates can be found on URLs of network nodes.

```
onboard-mac val -u http://<ip/address/of/template>
```

## Zip the files

```
zip -r 0L.zip ./.0L/*
```

## Send the Zip file to your operator

## Delete the `onboard` app

The app was just copied to the path you were in. Just do `rm onboard-mac`

