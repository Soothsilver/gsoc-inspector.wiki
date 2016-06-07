You may specify custom hit conditions to create more complex breakpoints.

To do this, first create a class that implements the following interface:

```Java
public interface CustomHitCondition {
  String getName();
  boolean isHit(InspectorState state, Object[] args);
}
```
The class must also have a parameterless constructor.

Custom hit conditions must be loaded into the Inspector using configuration files like this:

`jpf-inspector.custom_hit_conditions=my.Custom1,my.Custom2`

where `my.Custom1` and `my.Custom2` are classes in the native classpath.

The hit conditions may then be used in the same way as built-in hit conditions, both in asserts and in breakpoints. 

To create a breakpoint using a custom hit condition, use commands like this:

`>create breakpoint pos=Filename.java:80 and Custom1()`
`>create breakpoint Custom2(#stackFrame, i == 4)`

where `Custom1` and `Custom2` are strings returned by the hit condition’s getName method and #stackFrame and i==4 are expressions that, at each time the breakpoint might be hit, are evaluated and sent to the isHit method as elements of the args array.

A custom hit condition is instantiated when its breakpoint is created and there is one instance per breakpoint. The hit condition may keep values stored in its instance fields. It will get a chance to update them each time its isHit method is called (which, if it’s a standalone hit condition, would be at least before each instruction).

**Consideration:** For debugging purposes, the custom hit condition may want to have access to the output stream so that it can print information to the console. However, to keep the interface simple, an output stream is not provided. Use `System.out` for debugging.

**Maintainer documentation (rationale for decisions):**
* I suggest implementing custom breakpoints as hit conditions rather than breakpoitns. This will allow them to be combined with other conditions such as pos=Filename.java:80 which may be very useful.
* Loading them as classes via configuration is an idiomatic way to do things in JPF.
* Using parentheses for arguments will make it easy to parse them and will work for conditions without and with parameters. Alternatively, we could also allow parameterless hit conditions to be specified as merely Custom1 instead of Custom1() but I’m not sure if that won’t result in conflicts.
