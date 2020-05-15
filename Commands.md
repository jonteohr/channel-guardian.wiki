## Available commands
_The prefix for all commands are `g!`_

### Admin commands
_The following commands are only available to members with the `Administrator` and `Manage channels` permissions._

* `g!protect <password> <#channel>`  
Protects the tagged `#channel` with the specified one-word `password`. If it's a Text Channel, then make sure you _tag_ it with the `#`-sign. If it's a voice channel, then simply type out its name.  
This will also edit permissions for the `@everyone` role, setting it to hidden for them.
* `g!unprotect <#channel>`  
Removes the password protection from the tagged channel. This will reset the permission back to its original state for the `@everyone` role.
* `g!settings list`  
Lists all available bot-settings you can change for your server.

### Public commands
_These commands are available to the public._

* `g!password`  
The bot will send a DM to the command author with instructions on how to gain access to a password protected channel. The author will have to know the password and server name. The bot will do the rest!