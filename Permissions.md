# Commands

Node                               | Description
---------------------------------- | -------------------------------------------------------------------------
grid.command.message.&lt;channel&gt;     | Allows users to talk in a certain channel. **Applies to global and server channels**
grid.command.subscribe.&lt;channel&gt;   | Allows users to subscribe to a certain channel.
grid.command.unsubscribe.&lt;channel&gt; | Allows users to un-subscribe from a certain channel. **Applies to global and server channels**

**Note:** Uses of ```&lt;channel&gt;``` are to be replaced with the channel names you want to grant access to.

# Auto-Subscribe

Node                               | Description
---------------------------------- | -------------------------------------------------------------------------
grid.autosubscribe.&lt;group&gt;         | If present subscribes a user to a certain auto-subscribe group (see [Configuration](Configuration#autosubscribe))

**Note:** Uses of ```&lt;group&gt;``` are to be replaced with the group to automatically subscribe a user to.