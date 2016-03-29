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

## Arithmetic
Java's arithmetic operation in bytecode always starts with two operands that push numeric values onto the stack and ends with a calculation operand.
There are several kinds of numeric operands:
* **Xconst_Y**:
````
    aconst_null;
    iconst_m1, iconst_0, iconst_1, iconst_2, iconst_3, iconst_4, iconst_5;
    lconst_0, lconst_1;
    fconst_0, fconst_1, fconst_2;
    dconst_0, dconst_1;
````
* **Xload**/**Xload_Y**:
````
    iload, lload, fload, dload, aload;
    iload_0, iload_1, iload_2, iload_3;
    lload_0, lload_1, lload_2, lload_3;
    fload_0, fload_1, fload_2, fload_3;
    dload_0, dload_1, dload_2, dload_3;
    aload_0, aload_1, aload_2, aload_3;
````
* **Xipush**
````
    bipush, sipush;
````
* **ldcX**
````
    ldc, ldc_w, ldc2_w;
````
* **invokeX**
````
````

## Arrays
Arrays can be either written to or read from with corresponding **xastore** or **xaload** operands.