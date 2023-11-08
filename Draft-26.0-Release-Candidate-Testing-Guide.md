# Testing Guide: Bitcoin Core 26.0 Release Candidate

_For feedback on this guide, please visit [#2xxxx](https://github.com/bitcoin/bitcoin/issues/)_

This document outlines some of the upcoming Bitcoin Core 26.0 release changes and provides steps to help test them. This guide is meant to be the starting point for experimentation and further testing, but is in no way comprehensive! After running through the steps in this guide, you are encouraged to do your own testing.

This can be as simple as testing the same features in this guide but trying it a different way. Even better, think of features you use regularly and test that they still work as expected in the release candidate. You can also read the [release notes][release notes] to find something not covered in this guide. **This is a great way to be involved with Bitcoin's development and helps keep Bitcoin running smoothly and bug-free! Your help in this endeavour is greatly appreciated.**


## Overview

Changes covered in this testing guide include:

* [V2 Transport - BIP 324](#V2-Transport---BIP-324) ([PR](https://github.com/bitcoin/bitcoin/pull/28196))
* [TapMiniscript](#TapMiniscript) ([PR](https://github.com/bitcoin/bitcoin/pull/27255))
* [Submit package](#Submit-Package)
* [macOS zip packaging](#MacOs-zip-packaging)
* [Ancestor Aware Funding](#Ancestor-Aware-Funding)
* [Outbound connection management](#Outbound-connection-management)
* [RPC: Accept options as named-only parameters](#RPC-Accept-options-as-named-only-parameters)
* [RPC: Importmempool](#RPC-Importmempool)
* [RPC: add getprioritisedtransactions](#RPC-add-getprioritisedtransactions)

***

For a comprehensive list of changes in Bitcoin Core 26.0, check out the [release notes][release notes].

## Preparation

### 1. Grab Latest Release Candidate

**Current Release Candidate:** [Bitcoin Core 26.0rc2][source-code] ([release-notes][release notes])

There are two ways to grab the latest release candidate: pre-compiled binary or source code. The source code for the latest release can be grabbed from here: [latest release source code][source-code]
      
If you want to use a binary, make sure to [grab the correct one for your system][binaries].

[source-code]: https://github.com/bitcoin/bitcoin/releases/tag/v26.0rc2
[binaries]: https://bitcoincore.org/bin/bitcoin-core-26.0/test.rc2/
[release notes]: https://github.com/bitcoin-core/bitcoin-devwiki/wiki/26.0-Release-Notes-Draft

### 2. Compile Release Candidate

**If you grabbed a binary, skip this step**

Before compiling, make sure that your system has all the right [dependencies][dependencies] installed. Since descriptor wallets are now the default, it is recommended that you **compile with sqlite**(`--with-sqlite=yes`), so make sure you have installed the `sqlite3` dependency.

For more information on compiling from source, here are some guides to compile Bitcoin Core for [UNIX/Linux](https://github.com/bitcoin/bitcoin/blob/master/doc/build-unix.md), [macOS](https://github.com/bitcoin/bitcoin/blob/master/doc/build-osx.md), [Windows](https://github.com/bitcoin/bitcoin/blob/master/doc/build-windows.md), [FreeBSD](https://github.com/bitcoin/bitcoin/blob/master/doc/build-freebsd.md), [NetBSD](https://github.com/bitcoin/bitcoin/blob/master/doc/build-netbsd.md), and [OpenBSD](https://github.com/bitcoin/bitcoin/blob/master/doc/build-openbsd.md).

[dependencies]: https://github.com/bitcoin/bitcoin/blob/master/doc/dependencies.md

### 3. Setting up command line environment

First, create a temporary data directory
```shell
export DATA_DIR=/tmp/26-rc-test
mkdir $DATA_DIR
```

Next, specify the following paths. For source compiled, start from the root of your release candidate directory and run:

```shell
export BINARY_PATH=$(pwd)/src
```

For the downloaded binary, start from the root of the downloaded release candidate (cd ~/bitcoin-26.0rc2, for example) and run:
```shell
export BINARY_PATH=$(pwd)/bin
```

To avoid specifying the data directory (`-datadir=$DATA_DIR`) on each command, below are a few extra variables to set.
```shell
alias bitcoind-test="$(echo $BINARY_PATH)/bitcoind -datadir=$DATA_DIR"
alias bcli="$(echo $BINARY_PATH)/bitcoin-cli -datadir=$DATA_DIR"
```

The commands throughout the rest of the guide will look like:

```shell
bcli [cli args]
```


**Start node**
```shell
echo "regtest=1" >> $DATA_DIR/bitcoin.conf
```
```shell
 bitcoind-test
```

```shell
2023-11-05T13:42:54Z Bitcoin Core version v26.0rc2 (release build)
2023-11-05T13:42:54Z Using the 'x86_shani(1way,2way)' SHA256 implementation
2023-11-05T13:42:54Z Using RdSeed as an additional entropy source
2023-11-05T13:42:54Z Using RdRand as an additional entropy source
2023-11-05T13:42:54Z Default data directory /home/max/.bitcoin
2023-11-05T13:42:54Z Using data directory /tmp/26-rc-test/regtest
2023-11-05T13:42:54Z Config file: /tmp/26-rc-test/bitcoin.conf (not found, skipping)
```
Stop the daemon
```shell
Ctrl + C
```
Look at the logs and ensure you are running the correct version.


### 4. Reset testing environment

Between sections in this guide, it's recommended to stop your node and wipe the data directory. You can use the commands provided below.

**Stop node**
```shell
bcli stop
```

**Wipe and recreate the directory**
```shell
rm -r $DATA_DIR
mkdir $DATA_DIR
```

***

## V2 Transport - BIP 324

Before beginning make you you have already [stopped your node and cleaned the datadir](#4-reset-testing-environment).

Add `signet=1` and `v2transport=1` in the bitcoin.conf to use the signet network for testing.

```shell
echo "signet=1" >> $DATA_DIR/bitcoin.conf
echo "v2transport=1" >> $DATA_DIR/bitcoin.conf
```

```shell
bitcoind-test -daemon
```

Connect to a signet node supporting V2. Two nodes on signet that should support V2 Transport are: 

* `bitcoin.achow101.com:38333`
* `175.45.182.145:38333`.

```shell
bcli bcli addnode <node ip or hostname>:38333 add true
```

Check that you have successfully connected using V2 Transport:

```shell
bcli getpeerinfo
```

```shell
[
  ...
  {
    "id": 15,
    "addr": "bitcoin.achow101.com:38333",
    ...
    "connection_type": "manual",
    "transport_protocol_type": "v2",
    "session_id": "7c081213779063150191fe0295da0dd18d95c9b4dc67809cc4ed9fb9e112ca71"
  }
]
```

This successfully tested manual v2 connections. To see more logging consider enabling net logging with:

```shell
bcli logging "[\"net\"]"
```

To view anything related to V2 Transport the logs:

```shell
cat $DATA_DIR/signet/debug.log | grep v2
```

Please check to see if you have also connected to an automatic v2 peer which is one that you didn't explicitly try to connect but your node would have become aware of via gossip.

Once the test is successful, don't forget to [stop your node and clean the datadir](#4-reset-testing-environment).

***

## TapMiniscript

Before beginning make you you have already [stopped your node and cleaned the datadir](#4-reset-testing-environment).

We can run this test on regtest:

```shell
echo "regtest=1" >> $DATA_DIR/bitcoin.conf
```



To begin 
2) use the following descriptor `tr(multi_a(2,029ffbe722b147f3035c87cb1c60b9a5947dd49c774cc31e94773478711a929ac0,025f05815e3a1a8a83bfbb03ce016c9a2ee31066b98f567f6227df1d76ec4bd143,025625f41e4a065efc06d5019cbbd56fe8c07595af1231e7cbc03fafb87ebb71ec))`
3) Observe it works??

```shell
bitcoind-test -daemon
```
```shell
bcli -regtest createwallet test-wallet
```

I have a descriptor that you will use to test this feature.

`or_d(pk(tprv8ZgxMBicQKsPerQj6m35no46amfKQdjY7AhLnmatHYXs8S4MTgeZYkWAn4edSGwwL3vkSiiGqSZQrmy5D3P5gBoqgvYP2fCUpBwbKTMTAkL/*),and_v(v:pk(tprv8ZgxMBicQKsPd3cbrKjE5GKKJLDEidhtzSSmPVtSPyoHQGL2LZw49yt9foZsN9BeiC5VqRaESUSDV2PS9w7zAVBSK6EQH3CZW9sMKxSKDwD),and_v(v:pk(tprv8iF7W37EHnVEtDr9EFeyFjQJFL6SfGby2AnZ2vQARxTQHQXy9tdzZvBBVp8a19e5vXhskczLkJ1AZjqgScqWL4FpmXVp8LLjiorcrFK63Sr),older(10))))`


Assuming `tprv8ZgxMBicQKsPerQj6m35no46amfKQdjY7AhLnmatHYXs8S4MTgeZYkWAn4edSGwwL3vkSiiGqSZQrmy5D3P5gBoqgvYP2fCUpBwbKTMTAkL` is represented as A,

`tprv8ZgxMBicQKsPd3cbrKjE5GKKJLDEidhtzSSmPVtSPyoHQGL2LZw49yt9foZsN9BeiC5VqRaESUSDV2PS9w7zAVBSK6EQH3CZW9sMKxSKDwD` is represented B and ,
`tprv8iF7W37EHnVEtDr9EFeyFjQJFL6SfGby2AnZ2vQARxTQHQXy9tdzZvBBVp8a19e5vXhskczLkJ1AZjqgScqWL4FpmXVp8LLjiorcrFK63Sr` is represented as C.

This descriptor consists of an `"or"` condition and an `"and"` condition.

scriptPubKey from the descriptor will be
```
<pk(A)> OP_CHECKSIG OP_IFDUP OP_NOTIF
  <pk(B)> OP_CHECKSIGVERIFY <pk(C)> OP_CHECKSIGVERIFY 10 OP_CHECKSEQUENCEVERIFY
OP_ENDIF
```


Once the test is successful, don't forget to [stop your node and clean the datadir](#4-reset-testing-environment).


***

## Submit package

Main contact: glozow

### PR

[bitcoin/bitcoin#27609](https://github.com/bitcoin/bitcoin/pull/27609) rpc: allow submitpackage to be called outside of regtest

### Proposed way to test in testing guide

1) run on regtest
2) TBD

***

## MacOs zip packaging

Main contact: hebasto/fanquake

### PR

[bitcoin/bitcoin#28432](https://github.com/bitcoin/bitcoin/pull/28432) build: Produce a .zip for macOS distribution

### Proposed way to test in testing guide

1) compile from source on a mac and check zip works

or

1) download zip from bitcoincore.org and check it works

***

## Deprecation of creating new legacy wallets

Main contact: furszy/maflcko

Not sure if this one is valuable to ask users to test as it's a simple change and it's been confirmed in comments.

### PR

[bitcoin-core/gui#764](https://github.com/bitcoin-core/gui/pull/764) Remove legacy wallet creation

### Proposed way to test in testing guide

1) Run GUI
2) Observe can't create legacy wallet

***

## Ancestor Aware Funding

Main contact: murchandamus

### PR

[bitcoin/bitcoin#26152](https://github.com/bitcoin/bitcoin/pull/26152) Bump unconfirmed ancestor transactions to target feerate

### Proposed way to test in testing guide

1) Run on regtest
2) Mine yourself a few block rewards
3) Send yourself a ton of unconfirmed transactions with increasing recipient amounts and feerates
4) Note the feerates you are asking for, which ancestors get bumped by the transaction, and which feerates your new child actually pays

***

## Outbound connection management

Main contact: amiti/mzumsande

### PR

[bitcoin/bitcoin#27213](https://github.com/bitcoin/bitcoin/pull/27213) p2p: Diversify automatic outbound connections with respect to networks

### Proposed way to test in testing guide

1) Run on mainnet
2) Add multiple networks (tor, I2P, CJDNS)
3) Observe that node connects to at least one peer in all of these networks
4) Make sure to include clear instructions to stop IBD after the test in finished

Alternative testing using warnet

1) Run warnet with hundreds of IPV4 nodes and a handful of tor/i2p/cjdns nodes
2) Observe that the multi network nodes all find and connect with each other

(idea is that before the PR a multi network node would be happy just connecting to the plentiful IPV4 nodes)

***

## RPC: Accept options as named-only parameters

Main contact: ryanofsky

### PR

[bitcoin/bitcoin#26485](https://github.com/bitcoin/bitcoin/pull/26485) RPC: Accept options as named-only parameters

### Proposed way to test in testing guide

1) Run on regtest
2) Call the importmempool RPC using named-only parameters

***

## RPC: Importmempool

Main contact: maflcko

### PR

[bitcoin/bitcoin#27460](https://github.com/bitcoin/bitcoin/pull/27460) rpc: Add importmempool RPC

### Proposed way to test in testing guide

1) Run on regtest
2) Export mempool using???
3) Import mempool using RPC
4) Observe??

***

## RPC: add getprioritisedtransactions

Main contact: glozow

### PR

[bitcoin/bitcoin#27501](https://github.com/bitcoin/bitcoin/pull/27501) mempool / rpc: add getprioritisedtransactions, delete a mapDeltas entry when delta==0

### Proposed way to test in testing guide

1) Run on regtest
2) Call RPC
3) Observe??

***

Kudos if you make it this far 👏🎉

Thanks for your contribution and for taking the time to make Bitcoin awesome. For feedback on this guide, please visit [#2xxxx](https://github.com/bitcoin/bitcoin/issues)