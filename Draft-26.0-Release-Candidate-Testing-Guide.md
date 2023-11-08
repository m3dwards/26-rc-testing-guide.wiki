# Testing Guide: Bitcoin Core 26.0 Release Candidate

_For feedback on this guide, please visit [#2xxxx](https://github.com/bitcoin/bitcoin/issues/)_

This document outlines some of the upcoming Bitcoin Core 26.0 release changes and provides steps to help test them. This guide is meant to be the starting point for experimentation and further testing, but is in no way comprehensive! After running through the steps in this guide, you are encouraged to do your own testing.

This can be as simple as testing the same features in this guide but trying it a different way. Even better, think of features you use regularly and test that they still work as expected in the release candidate. You can also read the [release notes][release notes] to find something not covered in this guide. **This is a great way to be involved with Bitcoin's development and helps keep Bitcoin running smoothly and bug-free! Your help in this endeavour is greatly appreciated.**


## Overview

Changes covered in this testing guide include:

* V2 Transport (BIP 324) - PR #28331
* TapMiniscript - PR #27255
* Submit package including new restrictions - PR #27609
* Macos zip packaging - PR #28432
* Importmempool rpc - PR #27460
* RPC: Accept options as named-only parameters - PR #26485
* Ancestor Aware Funding - PR #26152
* Outbound connection management - PR #27213
* RPC: add getprioritisedtransactions - PR #27501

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



Kudos if you make it this far 👏🎉

Thanks for your contribution and for taking the time to make Bitcoin awesome. For feedback on this guide, please visit [#2xxxx](https://github.com/bitcoin/bitcoin/issues)