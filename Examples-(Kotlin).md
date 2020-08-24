## Kotlin Examples
jdautils is optimized for kotlin, which means if you use Kotlin, things will be a whole lot easier for you! Please see below for some examples of how to use certain features of jdautils.

##### Turn a String into a color for sending in embeds and such.
[`"#abc123".toColor()`](https://jaimss.github.io/jdautils/dev.jaims.jdautils/kotlin.-string/to-color.html)
This simply **extends** Kotlin's String and turns a hex code into a string.

##### Send a message to a channel.
[`someChannel.send("someMessage. Embed, Message, or String").queue()`](https://jaimss.github.io/jdautils/dev.jaims.jdautils/net.dv8tion.jda.api.entities.-message-channel/send.html)
- This one will delete itself after a certain amount of seconds: (the 5 is optional for the delay)

[`someChannel.send("message").cleanup(5).queue()`](https://jaimss.github.io/jdautils/dev.jaims.jdautils/net.dv8tion.jda.api.requests.restaction.-message-action/cleanup.html)

##### Checking Perms
There is also a way to check if a user/member has a specific role.
You can see the docs for checking a [user here](https://jaimss.github.io/jdautils/dev.jaims.jdautils/net.dv8tion.jda.api.entities.-user/has-role.html). These can return null if the user isn't in the guild you specify. For this reason, there is also a way to check a [member](https://jaimss.github.io/jdautils/dev.jaims.jdautils/net.dv8tion.jda.api.entities.-member/has-role.html) for a role. This will never return null, and will let you know if they have a certain role.

##### Message Builder
```kotlin
fun example(channel: TextChannel) {
    val msg = createMessage {
        content = "Content"
        setEmbed {
            title = "title"
            description = "description!"
        }
    }
    val emb = createEmbed {
        title = "title"
        description = "desc"
    }
    channel.send { msg }
    channel.send { emb.asMessage() }
}
```

##### Others
There are all sorts of cool things like this. You can read over the full [docs](https://docs.jaims.dev/jdautils/docs/jdautils/index.html) for details.
