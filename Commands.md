## Informational commands
### `hello`
The `hello` command prints a simple text message. This is a self-test command that should always work. If it doesn't, there must be some error in JPF Inspector or your JPF installation.
### `help`
The `help` command lists possible commands you can use. It does not print full descriptions, though, so you may want to refer to this wiki page for details. Also, commands do not automatically register into the `help` command so it is possible some newer commands will not be document in the help message.
### `quit` 
Syntax:
```
quit
exit
```
The `quit` command terminates the running system process via a `System.exit(0)` call. This will close the Inspector, the shell and the running JPF instance non-gracefully.

