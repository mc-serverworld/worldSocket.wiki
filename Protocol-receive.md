**SYSTEM** system message

`%NAME% - user name`
* SYSTEMS:JOIN:%NAME% when someone joined the network.

* SYSTEMS:QUIT:%NAME% when someone left the network.

***

**MESSAGE** incoming message

```
%CHANNEL% - channel name
%SENDER% - sender name
%MESSAGE% - the message
```
* MESSAGE:%CHANNEL%:%SENDER%:%MESSAGE% message come from channel.

* MESSAGE:GLOBAL:%SENDER%:%MESSAGE% someone send a message to everyone.

* MESSAGE:TELL:%SENDER%:%MESSAGE% someone send the message to you.