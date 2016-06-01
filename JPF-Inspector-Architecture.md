To be completed.
## Communication Diagram
The Inspector consists of these parts:

* Frontends 
  * These are specified in the application properties file and initialize the Inspector. Also see the wiki page on JPF Inspector startup sequence. After initialization, frontends are responsible for accepting commands from the user and sending them to the client and that's it.
  * There are two front-ends: A panel for JPF Shell and a command-line shell.
* Client
  * During initialization, it is the client that creates the server.
  * This takes commands from the frontend, parses them into an object and sends that object to the server. The server immediately returns the results and the client informs the user of these results.
* InspectorListener
  * This listener is automatically added to the debugged application.
  * This listener calls the server after each instruction so that, for example, breakpoints may be triggered.
* Server 
  * The server takes commands from the client, executes them and returns the results to the client.
  * The server can also be called by the InspectorListener. Methods that can be called from the Listener run on the JPF thread and are specially marked. 

## Threads
TODO

## Grammars
In the Inspector console, the user types commands. To parse these commands, they are first sent to an ANTLR-generated grammar at the client. This grammar outputs an instance of a command. However, for example, if the command is `print #thread.#stackFrame[1]`, the entire expression `#thread.#stackFrame[1]` will be parsed merely as a string.

Then, when the command is sent to the server