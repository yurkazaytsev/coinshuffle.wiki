# Coinshuffle protocol description:

## Motivation

This protocol is python implemetation of protocol described in [this paper](https://crypsys.mmci.uni-saarland.de/projects/CoinShuffle/coinshuffle.pdf) and inspired by [this java implementation](https://github.com/DanielKrawisz/Shufflepuff). 

## General protocol description

This protocol implemented as a state machine which start from configarable initial state and can evaluate its state to successfull final state or unsuccesfull final state. This machine have 1 input and 2 outputs. Machine input and output messages from another state machines implementing the same protocol and also a log outputs.

Every protocol implenetation is called player. 

Player initial state configured by the next patameters and objects:

* `coin`  is an object which is reliable for communitcation with bitcoin network
* `crytpo` is an object which is reliable for making ecnryption and decryption of messages
* `messages` is an object which is reliable for handling the messages between players
* `inchan` is an input channel for incoming messages from other players
* `outchan` is an output channel for outcomming messages to other players
* `logchan` is an logging channel for logging the evoluation of players state
* `session` is unique identificator of shuffling round for player
* `phase` is a phase of protocol round
* `amout` of bitcoins for shuffling
* `fee` for bitcoin transaction
* `sk` is a player signing key object for signing the messages and transaction
* `players` is an dictionary (associative array, kv-storage) where keys correspond to the number of player in the pool and value correspond to players verification key
* `addr_new` is a players outcome address for the joint transaction

  

Succesfull final state represent the properly made multiple inputs and outputs transaction for bitcoin network. Unsuccessfull final state represent the fail during the making of multiple input transaction.



  