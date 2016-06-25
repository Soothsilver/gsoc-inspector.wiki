This is an advanced topic. Please refer to [User Guide](User-Guide) first if you haven't read it already.

### hit condition
When creating a breakpoint, you must specify at least one hit condition. Hit conditions may be chained together with the connectives `and` and `or`. For example, you may put `position=Example.java:50 and i == 1` to create a breakpoint that will only hit when the value of `i` is `1` at the beginning of the 50th line of _Example.java_.

The `and` and `or` operators have the same priority and evaluate from right to left (are right-associative). For clarity, it is recommended that you always use parentheses when chaining multiple `and` or `or` operators together.

You may use the following hit conditions in your expressions. Much like with commands, many keywords in these hit conditions have abbreviated forms that may be combined.

See sections below for explanation of `[class name]` ,`[field name]`, `[method name]`  and `[filename]`.

The following list describes when exactly each hit condition triggers:

* `[hitcondition] and [hitconditoon]`: When both specified hit conditions trigger. The operator is short-circuiting and right-associative.
* `[hit condition] or [hit condition]`: When any specified hit condition triggers. The operator is short-circuiting and right-associative.
* `property_violated` (`pv`) : Whenever a JPF property becomes violated. This happens after a transition, after state is advanced.
* `position = [filename]:[line number]` (`pos`): When the first instruction on the given line is about to be executed. Note that the filename must be full. To avoid the need to write out full package names, you may use the wildcard asterisk. For example, `*AnExample*` will match `examples.AnExample.java`.


| Hit Condition Syntax | Abbreviated Form | Trigger |
| -------------------- | ---------------- | ----------- |
| [hit condition] and [hit condition] | | When both specified hit conditions trigger. The operator is short-circuiting and right-associative. |
| [hit condition] or [hit condition] | | When any specified hit condition triggers. The operator is short-circuiting and right-associative. |
| property_violated | pv | Whenever a JPF property becomes violated.
| position = [filename] : [line number] | pos  | When the first instruction on the given line is about to be executed. Note that the filename must be full. To avoid the need to write out full package names, you may use the wildcard asterisk. For example, `*AnExample*` will match `examples.AnExample.java`. |
| field_access = [class name] : [field name] | fa | When this field, of any instance of the class, is about to be referenced. |
| field_read = [class name] : [field name] | fr | When the program is about to read this field, of any instance of the class. |
| field_write = [class name] : [field name] | fw | Whe the program is about to write to this field, of any instance of the class. |
| method_invoke = [class name] : [method name] | mi | When this method is about to be invoked, regardless of instance. |
| instruction_type = [instruction type] | inst_type / it | Whenever an instruction of the specified type is about to be executed. The following instruction types exist: <ul><li>any</li><li>invoke/inv<li>return/ret<li>field_access/fa<li>field_read/fr<li>field_write/fw<li>condition/cond<li>lock <i>(i.e. MONITORENTER and MONITOREXIT)</i><li>array <i>(i.e. loads and stores of array elements)</i></ul> |
| object_created = [class name] | oc | Whenever an instance of this class has just been constructed. |
| object_released = [class name] | or | Whenever an instance of this class has just been freed by the garbage collectior. |
| exception_thrown = [class name] | et | Whenever an exception of the specified type is thrown. |
| thread_scheduled = [in/out/both] : [thread number] | ts | Whenever the specified thread is scheduled in or scheduled out. If the thread number is omitted, then the condition applies to all threads. |
| garbage_collection = [begin/end/both] | gc | Whenever garbage collection begins or ends. |
| choice_generator = [generator type] | cg | Whenever a choice generator of the specified type makes a choice. The following types exist:<ul><li>data<li>scheduling/sched<li>both/all</ul> |
| [expression] [operator] [expression] | | Whenever this boolean expression is true. All expressions in [Expression syntax](Expression-syntax) are possible if they evaluate into a value (and not a thread or a stack frame). The following operators are legal: `==`, `!=`, `<`, `<=`, `>`, `>=`. For example, `person.name == "John"` is a valid hit condition. |
| ( [expression] ) | | Same as `[expression]`. Use parentheses to specify priority when using `and`'s and `or`'s.
| [custom name]([arg1], [arg2], ...)| |When the custom hit condition evaluates to `true`. See [Custom Hit Conditions](Custom-Hit-Conditions).

### field name
An identifier of a field.
### method name
An identifier of a method.
### filename
A filename, relative or absolute. May contain alphanumeric characters, a dot, any slash, the colon (for drive letters), a dollar sign and also an _asterisk_ (*). The asterisk is a wildcard that means "any number of characters". A single file name may represents multiple files.
### class name
A class identifier (may be qualified).  May contain alphanumeric characters, a dollar sign and also an _asterisk_ (*). The asterisk is a wildcard that means "any number of characters". A single class name may represent multiple classes.

### EBNF syntax
This section may become outdated.

```EBNF
hit-condition ::= atomic-hit-condition
                | hit-condition "and" hit-condition
                | hit-condition "or" hit-condition

atomic-hit-condition ::=
  GARBAGE_COLLECTION "=" ("begin" | "end" | "all" | "both")
| CHOICE_GENERATOR "=" ("data" | "scheduling" | "sched" | "both" | "all")
| INSTRUCTION_TYPE "=" instruction-type
| POSITION "=" filename ":" integer
| PROPERTY_VIOLATED
| THREAD_SCHEDULED "=" ("in" | "out" | "both" | "all")
| THREAD_SCHEDULED "=" ("in" | "out" | "both" | "all") ":" thread-index
| field-accessor "=" class-name ":" field-name
| METHOD_INVOKE "=" class-name ":" method-name
| OBJECT_CREATED "=" class-name
| OBJECT_RELEASED "=" class-name
| EXCEPTION_THROWN "=" class-name
| expression relational-operator expression
| "(" hit-condition ")"
| custom-hit-condition-name "(" arguments ")"

Intentionally undocumented hit conditions:
| STATE_ADVANCED
| STEP_IN
| STEP_OVER
| STEP_OUT THREAD "=" thread-index STACK_FRAME "=" stack-frame-index
| SPECIFIC_INSTRUCTION THREAD "=" thread-index INSTRUCTION "=" class-name ":" method-name ":" instruction-index HIT_COUNT "=" integer
| ASSERT "(" filename ":" line-number ")" "(" hit-condition ")"

field-accessor ::= FIELD_WRITE | FIELD_READ | FIELD_ACCESS
```