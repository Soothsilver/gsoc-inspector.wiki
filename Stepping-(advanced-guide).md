### From legacy guide:

The default forward trace represents the longest program trace in the SuT which JPF Inspector recently traversed during backward stepping. It is a suffix of the current program trace that leads to the state where backward stepping has been started. The default forward trace should help users to find the state where JPF has been stopped and where the inspecting started.

Note that backward and forward steps (so/bso and si/bsi) are not fully complementary. The backward step over (command back_step_over) followed by the forward step over (step_over) reaches the original starting state only if the starting state is aligned to the first instruction on the current source code line. The same applies to other pairs of backward and forward stepping commands. If the starting state does not represent the first instruction on the given source code line (e.g., if the line is only partialy executed), then backward steps will backtrack over all executed instructions on the current line and undo also all instructions from the previous line. Subsequent forward step will terminate at the begining of next source line, i.e. at a different instruction than the instruction where the backward step started.

Be also aware of these two facts: (1) breakpoints are not disabled in the forward single-step execution and (2) breakpoint conditions are tested before each instruction is executed. Consequently, a step command may not move the program's execution forward if a breakpoint is hit on the current instruction (to be executed). On the other hand, breakpoints are ignored during backward steps.

Inspector also supports the mode in which the next choice at each state must be specified by the user (i.e., the user tells Inspector/JPF what choice from those provided by the current choice generator to use). This running mode is turned on by the command enable (ask | print*) (scheduling | data | all*) choice_generators [cg], where terms in brackets are alternatives and the defaults are marked with *. It is disabled by the disable command whose arguments are the same as for enable.

The first parameter tells Inspector whether to print the selected values (print) or ask the user for the choice (ask). The second parameter specifies what kinds of choice generators are considered.

For example, the command enable ask data cg means that Inspector will ask for the next choice at each data choice generator, and the command enable cg only prints the choices (values) used.

When Inspector asks for the next choice, the cg select <index> command can be used to specify its index. If the default forward trace exists then the choice (value) used in the trace is marked by *. Inspector prints the range of possible choices (indexes) and the description of each option. If the index is ommited then the default value is used. If a non-numeric value is selected then JPF stops execution just before the choice is selected and you can execute any other Inspector command. This can be used to disable asking for the choice.

Important note: this works only if the ChoiceGenerator.advance method is '''not''' called outside of the core state space traversal procedure. In particular, calling this method in a custom listener breaks the user selection of next choices.

If a different value for the CG (different choice) than the value specified in the default forward trace is used, then the current default forward trace is discarded. If a breakpoint is reached and JPF execution is stopped, then the default forward trace is empty. If the user executes a backward step (over any choice generator), the default trace is created (extended).

The used choice_generators [cg] command prints all used choices. Result of this command is separated into two parts. The first part contains used choices in the current program trace. The optional second part represents the default forward trace, if it exists. The source code location associated with each choice is printed too.

Choices in the default forward trace are provided to the user, if the asking mode is enabled. Choices are used directly if the user does not specify values of the CG (e.g., when the CG print mode is used or during forward stepping).