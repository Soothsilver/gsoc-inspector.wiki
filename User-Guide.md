Welcome to JPF Inspector, the debugger designed for debugging applications run using Java Pathfinder!

### JPF Inspector capabilities

If you use JPF with your application, as a model checker, verifier, or otherwise, your application runs under the JPF virtual machine which runs itself on top of the native virtual machine. This prevents normal debuggers from working at all.

JPF Inspector, however, is a fully featured GDB-like debugger for such applications. You may set breakpoints and step through your program, forwards and backwards, explore values of variables and fields, modify them and view call stacks. JPF Inspector goes beyond what GDB provides and also gives you additional debugging tools.

This user guide will get you started with basic capabilities of the Inspector. To understand more advanced features, check out the documentation page on [commands](Commands), [hit conditions](Hit-Condition-Expression-Syntax) and [expressions](Expression-synax) or browse [the table of contents](Home).

JPF Inspector is platform-independent.

### Launching JPF Inspector
First, download the `jpf-inspector` extension and the `jpf-shell` extension that the Inspector depends on.  In your `site.properties` file (see [creating a `site.properties` file](http://babelfish.arc.nasa.gov/trac/jpf/wiki/install/site-properties)), add references to these extensions.

For example, your `site.properties` file could look like this:

```
jpf-base-dir =  /home/jancik/jpf
jpf-core =      ${jpf-base-dir}/jpf-core
jpf-shell =     ${jpf-base-dir}/jpf-shell
jpf-inspector = ${jpf-base-dir}/jpf-inspector

extensions=${jpf-core}
```

Then, in your application configuration file, add a reference to the Inspector
 and specify the shell that you want to use:

For example, your `app.jpf` file could look like this:
```
@using jpf-inspector
shell=.shell.basicshell.BasicShell
target=[your_application_main_class]
```

If you want to use the command-line shell and not the graphical shell, use instead:
```
@using jpf-inspector
shell=.inspector.frontends.cmd.CommandLineShell
target=[your_application_main_class]
```
Then don't forget to build all extensions by running `ant build` inside `jpf-core`, `jpf-shell` and finally `jpf-inspector`. Then, you can start up a debugging session by running a line such as this:

```
$ java -jar ./jpf-core/build/RunJPF.jar ./app.jpf
```

While setting up your configuration, ensure that your application source files are in a `source_path` property, or else JPF won't be able to find them and Inspector capabilities will be greatly reduced.

### GUI
TODO

### Setting breakpoints
TODO

### Exploring program state
TODO

### Modifying values
When the debugged program is stopped, you set new values for its variables and fields using the command [`set`](Commands#set). To do this, execute `set [name] = [value]`, where `[name]` is any assignable location. It could be the name of a local variable, or perhaps an expression such as `#thread[2].#stackFrame[1].#stackSlot[4]`.

Here's some examples (for more, see [[Expression syntax]]).

  * `set my_bool = true` assigns `true` to a boolean variable.
  * `set my_charArray[10] = 'A'` assigns the character `A` to the character array at the index 10.
  * `set my_byte = my_Integer` assigns the current value of the existing variable `my_Integer` of the type `java.lang.Integer` to a byte variable.
  * `set my_const_Object = null` assigns the `null` value to the given reference variable (of any type).
  * `set my_String = "Alf rules"` assigns the given string constant to a string variable.
  * `set #heap[10].float_val = 3.1415f` assigns the Pi value defined as a float constant to the field `float_val` of the specified heap object.
  * `set my_double = NaN` - the user can assign special values `NaN` (`not-a-number`), `-inf` (`negative_infinity`), and `+inf` (`positive_infinity`) to floating point variables.

### Stepping
TODO

### Conclusion
This concludes the introductory user guide. In the table of contents at [[Home]], you will find more documentation on various advanced features of JPF Inspector.