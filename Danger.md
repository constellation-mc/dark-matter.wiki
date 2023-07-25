This page covers the Danger module of Dark Matter.

## InstrumentationAccess

InstrumentationAccess is a class which... Allows access to instrumentation.

Note that using instrumentation will create `.dark-matter/agent/dark_matter_instrumentation_agent.jar` inside player's instance directory.

If you need direct access to instrumentation, use `InstrumentationAccess.getInstrumentation()`. Be sure to check `canInstrument()` beforehand!

The other thing this class allows you to do, is retransform classes at runtime using ASM. A nice example of this would be [BlameLog](https://modrinth.com/mod/blame-log). Which patches AbstractLogger and Log4jLogger to prepend method caller's name.

The built-in instrumentation doesn't allow you to do much in terms of changing classes. You will only be able to modify method byte code and add/remove annotations. Other things are blocked by the JVM.

