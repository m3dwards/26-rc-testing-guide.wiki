# 26 RC Topics and how to test them

Topics proposed and how they could be tested by a user

* [V2 Transport - BIP 324](#V2-Transport---BIP-324)
* [TapMiniscript](#TapMiniscript)
* [Submit package](#Submit-Package)
* [macOS zip packaging](#MacOs-zip-packaging)
* [Deprecation of creating new legacy wallets](#Deprecation-of-creating-new-legacy-wallets)
* [Ancestor Aware Funding](#Ancestor-Aware-Funding)
* [Outbound connection management](#Outbound-connection-management)
* [RPC: Accept options as named-only parameters](#RPC-Accept-options-as-named-only-parameters)
* [RPC: Importmempool](#RPC-Importmempool)
* [RPC: add getprioritisedtransactions](#RPC-add-getprioritisedtransactions)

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
