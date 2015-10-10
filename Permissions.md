# Commands

Node                                    | Description
--------------------------------------- | -------------------------------------------------------------------------
grid.command.message.``<channel>```     | Allows users to talk in a certain channel. **Applies to global and server channels**
grid.command.subscribe.``<channel>```   | Allows users to subscribe to a certain channel.
grid.command.unsubscribe.``<channel>``` | Allows users to un-subscribe from a certain channel. **Applies to global and server channels**

**Note:** Uses of ```<channel>``` are to be replaced with the channel names you want to grant access to.
For instance when granting access to a channel called ```global``` you would need to grant the permission node ```grid.command.message.global``` for users to be able to message it.

# Auto-Subscribe

Node                               | Description
---------------------------------- | -------------------------------------------------------------------------
grid.autosubscribe.```group```     | If present subscribes a user to a certain auto-subscribe group (see [Configuration](Configuration#autosubscribe))

**Note:** Uses of ```<group>``` are to be replaced with the group to automatically subscribe a user to.
For instance when assigning users to a group called ```Administrators``` you'd need to grant the permission ```grid.autosubscribe.Administrators```.