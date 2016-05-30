### General 
This is a comprehensive list of commands that JPF Inspector knows. 
Commands are case-sensitive. All commands are in lower case.

### Abbreviations
Some commands and keywords may be written in several different ways. For example, `create` may also be written `cr` and `breakpoint` may also be written `bp`. If you want to use the command `create breakpoint`, then, you may write any of the following four combinations:

* `create breakpoint`
* `create bp`
* `cr breakpoint`
* `cr bp`.

When such abbreviations are possible for a command, they are listed on a second line in the syntax description in their abbreviated form. Not all possible combinations are written out in this document but all possible abbreviations are mentioned.

## Informational commands
### hello
Syntax: `hello`

The `hello` command prints a simple text message. This is a self-test command that should always work. If it doesn't, there must be some error in JPF Inspector or your JPF installation.
### help
Syntax: `help`

The `help` command lists possible commands you can use. It does not print full descriptions, though, so you may want to refer to this wiki page for details. Also, commands do not automatically register into the `help` command so it is possible some newer commands will not be document in the help message.
### print
Syntax: `print [expression]`

Prints the value of the given expression. See [[Expression syntax]] for details.

TODO: add the expression syntax here also.
### thread
Syntax:
```
thread
thread [id]
ti
ti [id]
```
(`ti` is an abbreviation of "thread info")


Prints information about the thread with the specified index, or about all threads if no index was specified.
The following information is reported for each thread:

* Name, if any
* State (running, blocked, terminated, ...)
* Whether the thread is a daemon thread
* Priority

Most often, you'll only be interested in the thread's state.

You can get the same information (and also the current call stack) by using the command `print #thread[id]`.
###  thread_pc
Syntax:
```
thread_pc
thread_pc [id]
thpc
thpc [id]
```
Prints the instruction the specified thread is currently executing. If no ID is specified, information about all threads is printed.

The following information is printed about the instruction:

* Location (file name, line number)
* Line of Java source code
* Class, method, bytecode instruction offset and bytecode instruction name

###
## Execution commands
### quit
Syntax: `quit` or `exit`

The `quit` command terminates the running system process via a `System.exit(0)` call. This will close the Inspector, the shell and the running JPF instance non-gracefully.
### run
Syntax: `run`

Starts or resumes execution of the system under test. While the system is running, no command should be used except for `break`. If the Inspector is running under a graphical JPF shell, and JPF is not already running, then this will cause the Verify command to be fired.

### continue
Syntax: `continue` or `cont`

This is merely an alias of `run`.
### break
Syntax: `break`

Suspends execution of the system under test.
### set

TODO
## Breakpoint-related commands
### create breakpoint
Syntax: 
```
create breakpoint [property1, property2, ...] [hit condition]
cr bp [property1, property2, ...] [hit condition]
```
Creates a new breakpoint with the specified properties that suspends the system under test when the specified `hit condition` becomes true. See [[Hit Condition Expression Syntax]] for details on how to specify a breakpoint's hit condition. The hit condition is mandatory but properties are not.

You may set zero or more properties for each breakpoint. A single property may not repeat. These are the possible properties:

* `name = [identifier]` sets the breakpoint's name for ease of debugging; the name must start with a letter or an underscore and must contain only letters, digits and underscores.
* `state = [disable|enable|log]` sets the breakpoint's initial state. Only an enabled breakpoint stops the program upon being hit. See [[Breakpoints (advanced guide)]] for details.
* `state = [dis|en|log]` does the same as above.
* Hit count check. When you set a hit count check, the breakpoint will only perform its action (stopping the program or logging the result) if the hit count check condition is met. You may set the conditions like this:
  * `[minimum] <= hit_count` will trigger if the breakpoint was hit at least `minimum` times.
  * `[minimum] < hit_count` will trigger if the breakpoint was hit more than `minimum` times.
  * `hit_count <= [maximum]` will trigger if the breakpoint was hit at most `maximum` times.
  * `hit_count < [maximum]` will trigger if the breakpoint was hit less than `maximum` times.
  * You may also use `hc` instead of `hit_count`.
  * `[minimum] <= hc <= [maximum]` will trigger if the breakpoint was hit at least `minimum` and at most `maximum` times. Other combinations of operators are also possible. Only `<=` and `<` are valid operators.
  * This hit count checks considers the path hit count only.

Examples:
```
create breakpoint name=testing_breakpoint (hit condition)
create breakpoint name=testing_breakpoint state=en (hit condition)
cr breakpoint state=disable 20<=hit_count < 50 (hit condition)
```
### show breakpoint
Syntax:
```
show breakpoint
sw bp
```
Displays a list of all existing breakpoints.


The output might look like this:
```
1 :  state=BP_STATE_ENABLED hits=0 hitsTotal=0 field_access=SecondTask:count
2 :  state=BP_STATE_ENABLED hits=0 hitsTotal=0 thread_scheduled=out:1
3 :  name=hello_breakpoint state=BP_STATE_ENABLED hits=0 hitsTotal=0 field_write=SecondTask:count
```
For each breakpoint, the following information is displayed:
* ID (use this to delete the breakpoint)
* Name (only if a name was specified during breakpoint creation)
* State (enabled, disable, or logging only)
* Hits (path hit count, see [[Breakpoints (advanced guide)]])
* Hits Total (total hit count)
* Hit Count Check Specification (only if hit count check was specified during breakpoint creation)
* Hit Condition

### delete breakpoint 
Syntax:
```
delete breakpoint [identification number]
del bp [identification number]
```
Deletes the breakpoint with the specified identification number. You may learn identification numbers of breakpoints by using the `show breakpoint` command. Deleting a breakpoint will _not_ change the identification numbers of other breakpoints.
## Single-stepping-related commands
### step_instruction
### step_over
### step_in
### step_out
### step_transition
### back_step_instruction
### back_step_over
### back_step_in
### back_step_out
### back_step_transition
## Choice generator-related commands
### used choice_generators
### enable/disable ask/print data/all/scheduling choice_generators
### choice_generators select *
### choice_generators select [id]
## Recording commands
JPF Inspector allows you to save (record) all commands executed in the current session into a file and replay (re-execute) them later in a batch manner. Recording starts automatically when JPF Inspector starts up and cannot be stopped. Only commands are recorded, not their results, so if configuration changes between the time you recorded a session and between the time you replay it, the results may change as well.
### record clear
Syntax:
```
record clear
rec clear
```
Clears all recorded commands from memory and reinitializes the recorder system as though it just started up again.
### record print
Syntax:
```
record print
rec print
```
Prints all recorded information to the console. The output may contain certain "special commands" with the prefix `callback_` that cannot be used directly by the user (TODO explain). The printed information is the same information that will be written to a file with the command `record save`.
### record save
Syntax:
```
record save [filename]
rec save [filename]
```
Saves all recorded information to the specified file. The filename may contain spaces. 
### record execute
Syntax:
```
record execute [filename]
rec ex [filename]
```
Loads a recording from the file named [filename] and replays them (executes them) immediately. When all recorded commands are executed, the `record execute` command returns. Some commands, however, are not replayed: the `record save` command is not replayed so that we won't overwrite the recording we are currently replaying; and the `record execute` command is not replayed to avoid infinite loops.
## Assertion-related commands
### assertions enable
Not yet implemented.
### assertions disable
Not yet implemented.
### assert
Syntax: `assert [filename:line] [hit condition]`

TODO
## Undocumented commands
I still don't know how callbacks work in the grammar.