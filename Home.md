# ARRCON
ARRCON is a commandline RCON application designed for usage with any type of game server that implements the [Source RCON Protocol](https://developer.valvesoftware.com/wiki/Source_RCON_Protocol) or some variation thereof.

The maximum packet size specified in the RCON protocol is 4kB, but many games don't seem to respect that and may send much larger packets.  
For this reason, the maximum packet size ARRCON can handle is 10kB.  
It can also handle multi-packet responses.