# Overview

ExtRedis maps almost 1 to 1 to Redis commands, based on the syntax off the official documentation it should be possible to use all of the commands from ExtRedis, although I will try to have as many examples as possible in this wiki for clarity

### Syntax

All ExtRedis command will follow this syntax

`"ExtRedis" callExtension <command>`

`"ExtRedis" callExtension [<command>, [<parameters>]];`

## Connecting

### Command

`Connect`

#### Parameters

`address` (Optional)

`port` (Optional)

`password` (Optional)

#### Examples

The following is the most basic way to connect to redis from arma, this uses completely default parameters, i.e localhost @ 6379, this is good for quick testing but you probably will never want to use this in production 

`"ExtRedis" callExtension "Connect";`

The following is the same thing as before but this time we specified the ip and port 

`"ExtRedis" callExtension ["Connect", ["localhost", 6379]];`

The following now includes password auth in the connection

`"ExtRedis" callExtension ["Connect", ["localhost", 6379, "password1234"]];`