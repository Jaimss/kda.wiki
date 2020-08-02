## Java Examples
Extension functions are one of the amazing features of Kotlin. They allow you to add features to things like the [`MessageAction#cleanup`](https://jaimss.github.io/jdautils/dev.jaims.jdautils/net.dv8tion.jda.api.requests.restaction.-message-action/cleanup.html), which will allow you to add a `.cleanup()` after you send a message and it will delete a certain amount of seconds later.

Unfortunately, in java, you can't use these. Extension functions compile to static reciever functions which means you will have to provide whatever it extends as the first parameter.

##### Color Example
For example, the [`String#toColor`](https://jaimss.github.io/jdautils/dev.jaims.jdautils/kotlin.-string/to-color.html) extension, which will turn a hex code into a color for embeds, can be used in Kotlin like `#abc123.toColor()`.

In Java, you will need to import the static function or call `ClassNameKt#staticMethod`, so for example with `String#toColor` you would call `UtilitiesKt.toColor("#abc123")`.

If you have any other questions, please ask in my discord!