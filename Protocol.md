# Coinshuffle protocol description:

## Motivation

This protocol is python implemetation of protocol described in [this paper](https://crypsys.mmci.uni-saarland.de/projects/CoinShuffle/coinshuffle.pdf) and inspired by [this java implementation](https://github.com/DanielKrawisz/Shufflepuff). 

## General protocol description

This protocol realized as a state machine which start from configarable initial state and can evaluate its state to successfull final state or unsuccesfull final state. This machine have 1 input and 2 outputs. Machine input and output messages from another state machines implementing the same protocol and also make a log outputs.

Every protocol implenetation is called player. 

Player initial state configured by the next patameters and objects:

* amout of bitcoins for shuffling
* fee for bitcoin transaction
  

Succesfull final state represent the properly made multiple inputs and outputs transaction for bitcoin network. Unsuccessfull final state represent the fail during the making of multiple input transaction.



  