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

Opcodes from `lcmp`(0x94) to `if_acmpne`(0xa6) will be defined as **C**, which means _comparison_.

Opcode `goto`(0xa7) will be defined as **G**;

opcode `jsr`(0xa8) will be defined as **J**;

opcode `ret`(0xa9) will be defined as **R'**.

Opcode `tableswitch`(0xaa) and opcode `lookupswitch`(0xab) will be defined as **W**.

Opcodes from `ireturn`(0xac) to `return`(0xb1) will be defined as **R**.

Opcodes from `getstatic`(0xb2) to `putfield`(0xb5) will be defined as **F**.

Opcodes from `invokevirtual`(0xb6) to `invokedynamic`(0xba) will be defined as **I**.

Opcode `new`(0xbb) will be defined as **N**;
opcode `newarray`(0xbc) will be defined as **N<sub>A</sub>**;
opcode `anewarray`(0xbd) will be defined as **N'<sub>A</sub>**.


Opcodes that aren't mentioned here will be defined as **ε**.
