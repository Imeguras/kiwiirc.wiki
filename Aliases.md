## About

Aliases are configurable client side commands, that are intended to be used as command shortcuts for the server side. They can also be used to customize command nomenclature or avoid client-server command collisions.

They can be configured either on the static/config.json, or by the user on the aliases tab. On nextclient the aliases tab is located on the top left side after clicking the top left corner cog symbol.

### Syntax

You can denote the existence of a comments like you normally would with the most used scripting deliminator, prefixing the comment text with the character `#`, for example:

```
# this is an awesome comment!
```

To create a new alias you can do so by typing:

```
/<ClientCommand> <ServerSideCommand> <Parameters>
```

That is first you type in the command that users will use with KiwiClient, followed by command you want to execute on the server side, and finally the parameters and other optional stuff. You didn't fully understand? heres an easy example!

```
#kiwi users will type /partFromMemeChannel making them leave the #meme channel
/partFromMemeChannel /part #meme
```

#### Variables and Modifiers

You can also use variables and modifiers to impose a behavior to a certain alias. For example just like in bourne shell scripting you can use \$1 to refer to the first word in \<Parameters\>, for example:
```
# Sends a private single worded message to the user Imeguras
/message /msg Imeguras $1
# Writing /message Hello Good Friend
# would result in the user Imeguras receiving a private message containing ONLY "Hello"

# Send a single worded message to user Imeguras, prefixed by Hello
/message /msg Imeguras Hello $2
# Writing /message fetch Imeguras 
# will result in user Imeguras, receiving ONLY "Hello Imeguras", disregarding the word "fetch" all together
```

If you desire to for example allow more than a word in the example described above you can do so by suffixing it with the character \+, heres a demonstration:
```
# Sends a private message to the user PrawnSalad
/message /msg PrawnSalad $1+
# With the input described above, this will instead result in user PrawnSalad receiving a message from you containing "Hello Good Friend"
```

A variable you are also likely to end up using, if not already doing so is `$channel`. As you likely guessed, it refers to the channel you sent the command message to, heres an example: 
```
# Leaves the current channel
/smash /part $channel
# if you send this command in #chat it would result in the server receiving "/part #chat"
```