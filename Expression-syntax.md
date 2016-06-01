Several JPF Inspector commands, most notably the `print` command, take various expressions as arguments. This page explains the syntax of these expressions.

Expressions may have an atomic type or a structured type. To access members of a structured type, use the `.` operator, for example, `#heap[30].value` prints the member `value` of the object returned by the expression `#heap[30]`.

## Examples

* `#thread[2]` gives the thread with index 2
* `#thread[2].#stackFrame[0]` gives the topmost stack frame of thread 2
* `#stackFrame` gives the topmost stack frame of the active thread
* `#thread.#stackFrame.var` gives the value of the local variable `var`
* `#heap[*]` gives a list of all objects on the heap
* `#heap[java.*]` gives a list of all objects on the heap whose class is in the `java` namespace
* `#heap[424]` gives the object on the heap with index 424
* `#heap[0xFF]` gives the object on the heap with index 256
* `#thread[2].#stackFrame[1].p2.left` gives the value of the field `left` of the object in the local variable or parameter `p2` on the second stack frame from the top on the thread with index `2`

TODO add more example when this starts to work more correctly
## Comprehensive list

### Root expressions

An expression may start with the following:

* `#heap[filter]` to access the heap entry list using the specified filter
* `#heap[i]` to access a Java object at index `i` on the heap
* `#static[---]` TODO
* `#thread[i]` to access a thread with index `i`
* `#thread` to access the current thread
* a primitive constant, such as `2`.

If none of these begin the expression, then the current thread is accessed implicitly.
### heap entry list
No members.

Created by the expression `#heap[filter]`, it gives a list of all heap objects, in short form, whose class name matches the string `filter`. For example, `#heap[*]` gives all objects on the heap and `#heap[java.lang.String]` gives all strings on the heap.

### thread
Members:
 * `#stackFrame[i]` to access the `i`-th stack frame, where `0` is the topmost stack frame.
 * `#stackFrame` to access the topmost stack frame
 * If no stack frame is specified, the topmost one is accessed implicitly.

A thread may also be printed out on its own.

### stack frame
Members:
* `#stackSlot[i]` to access the Java object at index `i`
* `#static[--]` TODO
* `#field[--]` TODO
* `#outerClass` TODO
* `#this` TODO
* `#super` TODO
* `name` to access a variable or parameter named `name`

A stack frame may also be printed out on its own.
### Java object
Members:
* `#static[--]` TODO
* `#field[--]` TODO
* `#outerClass` TODO
* `#this` TODO
* `#super` TODO
* `name` to access a field named `name`

A Java object may also be printed out on its own to give its long form description.