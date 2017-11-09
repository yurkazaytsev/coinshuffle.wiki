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
* `change` is players change address for the joint transaction

The protocol not specified the full interface of the object used in the implementation but it expect the used objects to have some methods and properties. Description of such properties described below.

Succesfull final state represent the properly made multiple inputs and outputs transaction for bitcoin network. Unsuccessfull final state represent the fail during the making of multiple input transaction.

## Requirement for the objects

### Coin object  

Coin object should be able to make the following:

* `coin.address(public_kye)` - this method should get an wallet address from players public key
* `coin.sufficient_funds(address, amount)` - this method should check for sufficient amount of funds in output with selected address
* `coin.check_double_spend(transaction)` - this method should check for possible double spend from inputs in transaction  
* `coin.make_transaction(amount, fee, inputs, outputs, changes)` - this method should prepare the transaction with selscted amount and fee for the inputs, outputs and change outputs for players. inputs, and changes is expect to be dictionary with players verification keys as a keys and addresses as a values. Outputs in supposed to be vector or set.    

### Crypto object

Crtypto object should be able to make the following:
* `crypto.generate_the_key_pair()` - this method should generate the Ecnryption\Decryption key pair
* `crytpo.export_public_key()` - this method should get the public (Encryption) key from the generated key pair
* `crypto.encrypt(message , pubkey)` - this method should encrypt the message with public key (`pubkey`)
* `crypto.decrypt(message)` - this method should decrypt message from ciphertext. It raise an exception if decryption is failed
 
### Messages object

Messages object should have the following fields:   
* `messages.packets` -  represent the object of sequence of packets in the message
* `messages.phases` -  represent the aliases for the phases of the protocol

Messages object should have the following methods:
* `messages.add_encryption_key(ek, change)` - add a packet which is contain encryption key (ek) and a change address.
* `messages.add_str(string)` - add a packet which contain the string
* `messages.add_hash(hash_value)` - add a packet with hash_value. 
* `messages.clear_packets()` - clear the all packets in the message
* `messages.shuffle_packets()` -  shuffle the packets in the message
* `messages.get_session()` - get the session value from the _last_ packet
* `messages.get_number()` - get the number value from the _last_ packet
* `messages.get_hash()` - get the hash value from the _last_ packet
* `messages.get_address()`- get the address value from the _last_ packet
* `messages.get_phase()` - get the phase value from the _last_ packet
* `messages.get_from_key()` - get the from_key value from the _last_ packet
* `messages.get_to_key()` - get the to_key value from the _last_ packet
* `messages.get_encryption_key()` - get the encryption key from the _last_ packet
* `messages.form_the_last_packet(sk, session, number, vk_from, vk_to, phase)` - form the packet for the send. `sk` is a singing key object. `session` is a session value, `number` is a number value, `vk_from` is a sender verification key, `vk_to` is a receiver verifivation key. If `vk_to` is set to `None` than message broadcasted for all players in the pool. `phase` is a phase of the protocol
* `messages.form_all_packets(sk, session, number, vk_from, vk_to, phase)` - form all packets for the send. `sk` is a singing key object. `session` is a session value, `number` is a number value, `vk_from` is a sender verification key, `vk_to` is a receiver verifivation key. If `vk_to` is set to `None` than message broadcasted for all players in the pool. `phase` is a phase of the protocol

Messages are prepared for sending with serialization:
`messages.packets.SerializeToString()`
Messages parsed from string with deserialization:
`messages.packets.ParseFromString(string)`

This simpliest way for making this object is to use google.protobuf specification. Some methods for Messages object are taken directly from it. 


### Inchan object and Outchan object

Inchan object should be able to receive the messages with method:

```incah.recv()```

Outchan object should be able to send the messages with method

```outchan.send()```

Inchan object should not block Outchan object and vice versa

### logchan

Logchan object should send data to log with `logchan.send()` method.

### Singin key object

Sign key object should be able to sign the message with method:

`sk.sign(message)`

and verify the message with its signature 
`sk.verify_messafe(signature, message)`

Succesfull final state represent the properly made multiple inputs and outputs transaction for bitcoin network. Unsuccessfull final state represent the fail during the making of multiple input transaction.

## Using the protocol

Protocol implemented as a class. Make the object with constructor
```
protocol = Round(coin, crypto, messages, inchan, outchan, logchan , session , phase, amount, fee, sk, players, addr_new, change)
``` 

And start the protocol evoluation with method
```
protocol.protocol_definition()
```
  