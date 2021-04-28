This document describes the modifications applied in order to add Ergo to Gravity.


## cmd/gravity/commands
### ledger.go
This file contains the functions used to make the adaptor.
* At the first of the file there is a var block for `AdaptorsConfig`, Ergo must be added like Waves and Ethereum.
* In `OraclesAddressByValidator` Ergo addresses must be added.
* In `createApp` function, `NewErgoAdapter` method must be called; implemented in `common/adaptors/ergo.go`.

## common/account
### chain.go
* Add chain type `Ergo` with represent name `erg`

### nebula.go
* Settings to work with Ergo's nebula will be added in this file.

### pubkey.go
* Operation with keys belonging to coins/tokens is handled here; Ergo's must be added

## common/adaptors
### interface.go
* All adaptors must have this interface. Ergo's interface is implemented in `ergo.go`. 

### ergo.go
* All interface methods and other methods required by adaptor is implemented in this file.

* Ergo does not have any Golang library; therefore a proxy (implemented in `Scala`) is supposed to connect Gravity to the Ergo backend.
* In order to have a client working with ergo proxy, a basic client with limited functionalities is implemented in `common/helpers/ergo.go`.
* In order to work with ergo backend, a proxy API call is made using the client in helpers.
* For more details see [ergo-adaptor](./Ergo-Adaptor).

### ergo_test.go
* Tests for adaptor methods.

### factory.go
* Like validators of Waves and Ethereum, Ergo validators are checked here.
* `NewErgoAdapterByOpts` must be called in `CreateAdaptor` function.

## common/helpers
### ergo.go
* Simple client for Ergo, which connects the gravity to the proxy.

## common/storage
### consuls.go
* In `formSignConsulsByConsulKey` function, Ergo account must be added.

## contracts/ergo
### gravity.scala
* See [gravity](./Gravity-contract).
### nebula.scala
* See [nebula](./Nebula-contract).

## oracle/node
### node.go
* In `New` function, call `NewErgoAdapter` like `NewEthereumAdaptor`.