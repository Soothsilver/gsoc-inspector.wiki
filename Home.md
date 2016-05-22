# JPF Inspector Home Page
**JPF Inspector** is a debugging tool for *Java Pathfinder*. You may attach the JPF Inspector to a program run using the Java Pathfinder virtual machine to debug it and step through it. It supports breakpoints and single-step execution (forward and backward) at different levels of granularity, and it allows the user to examine and modify program state (threads, call stacks, and heap objects). Unlike with standard debuggers (GDB), it is also possible to control thread scheduling explicitly.

**[Java Pathfinder (JPF)](http://babelfish.arc.nasa.gov/trac/jpf/)** is a framework for formal checking of Java programs. Its core consists of a virtual machine for Java bytecode, running itself on Java; this allows JPF to instrument the code and provide its own functionality for critical instructions. JPF is very extensible and many modules exist for various kinds of verification such as symbolic execution. JPF Inspector is one such JPF modul that focuses on debugging capability.

## Table of Contents

* [Main README file](https://github.com/Soothsilver/gsoc-inspector/blob/master/README.md)
* [JPF Inspector User guide](https://github.com/Soothsilver/gsoc-inspector/blob/master/documentation/md/userguide.md)
* *User Guide*
  * [Introduction to JPF Inspector](Introduction)
  * [Tutorial: Debugging an example application](Tutorial)
  * [Commands](Commands)
* *Internal Documentation*
  * [History](History)
  * [JPF Startup sequence](JPF Startup)
  * [JPF Inspector Startup sequence](JPF Inspector Startup)
  * [Migration from JPF6 to JPF8](Migration)