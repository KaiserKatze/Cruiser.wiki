# Decompiling
Decompiling of Java bytecode is divided by Cruiser into several parts:
* Parameter and Local Variable Analysis
* Arithmetic
* Arrays
* Accessing Constant Pool
* Control Flow
* Invoking Methods and Constructors
* Throwing and Handling Exceptions
* Synchronization
* Annotations

## Parameter and Local Variable Analysis
When parsing method signature in `method_info`, aka parameter table and return type, **Cruiser** counts the number of parameters(Np) and pass it to decompiling module. Then **Cruiser** retrieves the value(Nl) of member `max_locals` in corresponding `Code` attribute. 

## Context Free Grammar
To parse bytecode into tokens, we need to define a set of terminals, a set of non-terminals, a set of productions and a start symbol.
### Mapping opcodes into symbols
Opcodes from `aconst_null`(0x01) to `aload_3`(0x2d) will be defined as **V**, which means _value_.

Opcodes from `iaload`(0x2e) to `saload`(0x35) will be defined as **V'**.

Opcodes from `istore`(0x36) to `astore_3`(0x4e) will be defined as **A**, which means _assignment_.

Opcodes from `iastore`(0x4f) to `sastore`(0x56) will be defined as **A'**.

Opcodes from `iadd`(0x60) to `iinc`(0x84) will be defined as **Σ**, which means _calculation_.

Opcodes that aren't mentioned here will be defined as **ε**.
