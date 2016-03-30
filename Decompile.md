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
