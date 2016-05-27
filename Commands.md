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
### quit
Syntax: `quit` or `exit`

The `quit` command terminates the running system process via a `System.exit(0)` call. This will close the Inspector, the shell and the running JPF instance non-gracefully.
## Breakpoint-related commands
### create breakpoint
Syntax:
```
create breakpoint [property1, property2, ...] [hit condition]
cr bp [property1, property2, ...] [hit condition]
```
Creates a new breakpoint with the specified properties that suspends the system under test when the specified `hit condition` becomes true. See [[Hit Condition Expression Syntax]] for details on how to specify a breakpoint's hit condition.

TODO: add possible properties here.

