# Testing Guide: Bitcoin Core 26.0 Release Candidate

_For feedback on this guide, please visit [#2xxxx](https://github.com/bitcoin/bitcoin/issues/)_

This document outlines some of the upcoming Bitcoin Core 26.0 release changes and provides steps to help test them. This guide is meant to be the starting point for experimentation and further testing, but is in no way comprehensive! After running through the steps in this guide, you are encouraged to do your own testing.

This can be as simple as testing the same features in this guide but trying it a different way. Even better, think of features you use regularly and test that they still work as expected in the release candidate. You can also read the [release notes][release notes] to find something not covered in this guide. **This is a great way to be involved with Bitcoin's development and helps keep Bitcoin running smoothly and bug-free! Your help in this endeavour is greatly appreciated.**


## Overview

Changes covered in this testing guide include:

* [V2 Transport - BIP 324](#V2-Transport---BIP-324)
* [TapMiniscript](#TapMiniscript)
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
 cd $DATA_DIR && echo "regtest=1" >> bitcoin.conf && cd ~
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

Once the test is successful, don't forget to [stop your node and clean the datadir](#4-reset-testing-environment).

**Wipe and recreate the directory**
```shell
rm -r $DATA_DIR
mkdir $DATA_DIR
```

***

## V2 Transport - BIP 324

Main contact: sipa

BIP: [324](https://github.com/bitcoin/bips/blob/master/bip-0324.mediawiki)

### PRs

[bitcoin/bitcoin#28196](https://github.com/bitcoin/bitcoin/pull/28196) BIP324 connection support

None exhaustive list of related PRs

* [bitcoin/bitcoin#28634](https://github.com/bitcoin/bitcoin/pull/28634) test: BIP324: add check for detection of missing garbage terminator
* [bitcoin/bitcoin#28588](https://github.com/bitcoin/bitcoin/pull/28588) test: BIP324: add checks for v1 prefix matching / wrong network magic detection
* [bitcoin-core/gui#754](https://github.com/bitcoin-core/gui/pull/754) Add BIP324-specific labels to peer details
* [bitcoin/bitcoin#28331](https://github.com/bitcoin/bitcoin/pull/28331) BIP324 integration
* [bitcoin/bitcoin#28433](https://github.com/bitcoin/bitcoin/pull/28433) Follow-up to BIP324 connection support
* [bitcoin/bitcoin#28267](https://github.com/bitcoin/bitcoin/pull/28267) crypto: BIP324 ciphersuite follow-up
* [bitcoin/bitcoin#28008](https://github.com/bitcoin/bitcoin/pull/28008) BIP324 ciphersuite
* [bitcoin/bitcoin#27479](https://github.com/bitcoin/bitcoin/pull/27479) BIP324: ElligatorSwift integrations
* [bitcoin/bitcoin#24748](https://github.com/bitcoin/bitcoin/pull/24748) test/BIP324: functional tests for v2 P2P encryption

### Proposed way to test in testing guide

1) run on regtest
2) setup three nodes on different ports, 2 nodes supporting v2 protocol and 1 not
2) connect nodes together
3) check logs and see that the correct protocol is being used

Would it be possible to connect a to b and b to c and let a and c connect to each other using gossip? This would test both manual and automatic connections.

***

## TapMiniscript

Main contact: darosior

### PR

[bitcoin/bitcoin#27255](https://github.com/bitcoin/bitcoin/pull/27255) MiniTapscript: port Miniscript to Tapscript

### Proposed way to test in testing guide

1) Run on regtest
2) use the following descriptor `tr(multi_a(2,029ffbe722b147f3035c87cb1c60b9a5947dd49c774cc31e94773478711a929ac0,025f05815e3a1a8a83bfbb03ce016c9a2ee31066b98f567f6227df1d76ec4bd143,025625f41e4a065efc06d5019cbbd56fe8c07595af1231e7cbc03fafb87ebb71ec))`
3) Observe it works??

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