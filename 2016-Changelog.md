There were many changes during the 2016 update, but these are the major feature additions:

* [Custom hit conditions](Custom-Hit-Conditions)
* [[Aliases]]
* [Custom commands](Custom-Commands)
* Automated tests, including automated use case testing
* [Command-line shell](Commandline-Shell)
* New GUI elements
  * [[Quick Commands]]
  * [[Explorer Panel]]
  * [[Source Panel]]
  * [[Breakpoint Manager Panel]]
* New commands
  * wait, terminate
  * bst, bbhit, bfa
  * "&&" (concatenation operator)
  * change breakpoint
  * disable thread
* New hit conditions
  * method, class
  * la, lw, lr
  * not

In addition, we attempted to eliminate all known bugs, including:

* Shell tab tearing now works correctly.
* Stepping now works more often, including backwards stepping.
* JPF Inspector now works with JPF8 and Java 8.

The original GSoC proposal is:

* https://docs.google.com/document/d/17rPyo9Wk2hoAw0-PzrKiHEtaoTW_XboXCZiMjEUjZcw/edit?usp=sharing