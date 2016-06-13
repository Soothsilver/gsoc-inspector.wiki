This page described native threads that are running while JPF Inspector is active.

There are two major threads:

* The front-end thread
* The commands execution thread
* The callbacks thread
* The JPF thread

If the chosen front-end is the basic graphical shell, the the front-end thread is the Swing thread that responds to events such as mouse clicks. If the console front-end is used, then the front-end thread is simply the main thread of the application.

The commands execution thread is launched by the Inspector front-end. It waits for the user to type in a command and press Enter, then it executes the command. Thus, most commands (both their client and server operations) run entirely on the commands execution thread. However, the "run" command may launch the shell's Verify command. To do this, it _creates_ a new thread on which the command is launched and this new thread becomes the JPF thread (because the Verify command will call `jpf.run()`).

Both the commands execution thread and the JPF thread (via `InspectorListener`) may access server components, which is why synchronization is necessary. 

TODO how does callback thread work?

For synchronization, we mainly use condition variables. Condition variables exist on multiple objects but the most important one is the _StopHolder_ object that is used to start and stop JPF.

TODO explain _all_ the condition variables