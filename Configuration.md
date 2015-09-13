# Configuration Format
The plugin configuration utilizes a format called [Candle](https://github.com/Torchmind/Candle) which was designed to simplify application configurations to a level where users can easily understand it with a single look while allowing the application to change options as needed.

This document outlines all available configuration options organized by their sections.

# Global Configuration
The following elements are available within the ``global`` configuration section:

## format
**Description:** Defines the format applied to all chat messages.<br>
**Type:** ```String```<br>
**Default:** ```"[%1$s] <%2$s> %3$s"```<br>
**Allows default keyword:** Yes

The following variables are currently available:

Variable | Description  | Example              
-------- | ------------ | ---------------------
%1$s     | Channel Name | ```Global```         
%2$s     | Display Name | ```HighLordAkkarin```
%3$s     | Message      | ```Hey, there!```    

## defaultChannel
**Description:** Defines the global channel to subscribe to.<br>
**Type:** ```String```<br>
**Default:** ```"Global"```<br>
**Allows default keyword:** Yes

## registerShorthandCommands
**Description:** Defines whether shorthand commands like /g (global), /l (local server) and /c (channel) are registered.<br>
**Type:** ```Boolean```<br>
**Default:** ```true```<br>
**Allows default keyword:** Yes

## channels
**Description:** Defines a list of available channels.
**Type:** ```String Array```<br>
**Default:** ```["Global", "Admins"]```<br>
**Allows default keyword:** Yes

# Autosubscribe
The ```autosubscribe``` block defines a set of groups users can be assigned to on-join if they have enough permissions. A group is defined as a String Array. Auto-Subscribe groups are applied in addition to server and global groups.

**Example:**
```candle
admin = ["Global", "Admins"]
vip = ["Global", "VIP"]
```

# Server Configuration
In addition to the ```global``` and ```autosubscribe``` groups, it's possible to define groups named after the servers declared within BungeeCord's ```config.yml``.

The following options are available for overriding within those blocks:

## defaultChannel
**Description:** Defines the server channel to subscribe to.<br>
**Type:** ```String```<br>
**Default:** ```"Global"```<br>
**Allows default keyword:** Yes (equal to undefined)