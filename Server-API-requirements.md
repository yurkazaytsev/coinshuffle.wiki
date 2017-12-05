#  Coinshuffle server requirements

## General server requirements

Server should be able to set up SSL(version?) connection between client and server. 
Server should use protobuf [specification](https://github.com/yurkazaytsev/coinshuffle/blob/master/protobuf/message.proto) for messages. Server should accept and receive only messages of such type. The messages should have a stop-symbol (&#9166;) in the end of the string. 

## Enter the shuffling pool

After the SSL connection is established, client should send to server the message, containing only the `verification key` of the player and the and desired amount of shuffling coins in satoshi. This message should be unsigned:
```python
packet {
  from_key {
    key: "verification key value"
  }
  registration: {
   amount: value_in_satoshis
} 
```

If all is good with verification key, server should send back the empty message with session value and the number in the pool. 
```python
packet {
  session: "some session UUID"
  number: number_in_the_pool
} 
```
If something going wrong with handshake, server should send the blame message and force to close connection:

```python
packet {
  message {
    blame{
      reason: INVALIDFORMAT
    } 
 {
} 
```
## Forming the pool

Server should be able to form the pools of a players of fixed size `N`. Every player who send proper entering message should be added to the current pool. After the pool reach it's limit (`N`) it should broadcast the special message in the sockets in the pool:
```python
packet {
  packet {
    phase: ANNOUNCEMENT
    number: number_of_players

  }
}
``` 
After it every next player should go in the next pool. 

## Broadcast and unicast messages to the players

After the client is registred to be a player (it have a `session uuid` and number in the pool)
it switched to the game mode and can send and accept messages. THere are two types of messages 'broadcast' and 
'unicast'. 'broadcast' messages is messages for everyone in the pool and `unicast` messages is only from one player to another

Everytime when server accept the message from some of the client is should check:

- if the message have valid session uuid
- if the message have valid verification key
- if the message have valid number
- if the message have valid 'from_key' field
- if the message have valid or _null_ 'to_key' field

If the message have _null_ value for 'to_key' field, it means that it should be broadcasted for every pool member
If the message have not null value for 'to_key' is should be unicasted to the specified player in the protocol

## Blame messages

In the Blame phase players can exclude unreliable player from the pool.
If server got `n-1` messages from players to exclude player with verification key `excluded_key` then the player with this verifikation key should be excluded. The message should be in the following form:

```python
packet {
  packet {
    session: "session"
    from_key {
      key: "from_key"
    }
    phase: BLAME
    message {
      blame {
        reason: LIAR
        accused {
          key: "excluded_key"
        }
      }
    }
  }
}
```

## Lossing the connection

If one of the player loose connection (close the session) during the round of coinshuffling players should begin new Round without missing player.

Server should send the ndw incoming message. 

```python
packet {
  session: "some session UUID"
  number: number_in_the_pool
  message:{
    str:"New round"
  }  
} 
```


## Exit from shufflung pool

If everything goes goods client should close connection by itself



