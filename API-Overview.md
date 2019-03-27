# Overview

ExtRedis maps almost 1 to 1 to Redis commands, based on the syntax off the official documentation it should be possible to use all of the commands from ExtRedis, although I will try to have as many examples as possible in this wiki for clarity

This wiki is broken up by the datatypes that each command falls under

### Syntax

All ExtRedis command will follow this syntax

`"ExtRedis" callExtension <command>`

`"ExtRedis" callExtension [<command>, [<parameters>]];`
