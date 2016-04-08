# Format Checking
When a prospective `class` file is loaded by the Java Virtual Machine, the Java Virtual Machine first ensures that the file has the basic format of  a `class` file. This process is known as format checking. The checks are as follows:

* The first four bytes must contain the right magic number.<br />
  In `class` file compiled with Oracle's `javac`, the very magic number is 0xCAFEBABE.
* All recognized attributes must be of the proper length.<br />
  - `ConstantValue`

    ```
    attribute_length == 2
    ```

  - `Code`

    ```
    attribute_length == 12 + code_length + 8 * exception_table_length + length_sum(attributes)
    ```

  - `StackMapTable`

    ```
    attribute_length == 2 + length_sum(entries)
    ```

  - `Exceptions`

    ```
    attribute_length == 2 + number_of_exceptions * 2
    ```

  - `InnerClasses`

    ```
    attribute_length == 2 + 8 * number_of_classes
    ```

  - `EnclosingMethod`

    ```
    attribute_length == 4
    ```

  - `Synthetic`

    ```
    attribute_length == 0
    ```

  - `Signature`

    ```
    attribute_length == 2
    ```

  - `SourceFile`

    ```
    attribute_length == 2
    ```

  - `SourceDebugExtension`

    ```
    attribute_length == any
    ```

  - `LineNumberTable`

    ```
    attribute_length == 2 + 4 * line_number_table_length
    ```

  - `LocalVariableTable`

    ```
    attribute_length == 2 + 10 * local_variable_table_length
    ```

  - `LocalVariableTypeTable`

    ```
    attribute_length == 2 + 10 * local_variable_type_table_length
    ```

  - `Deprecated`

    ```
    attribute_length == 0
    ```

  - `RuntimeVisibleAnnotations`, `RuntimeInvisibleAnnotations`

    ```
    attribute_length == 2 + length_sum(annotations)
    ```

  - `RuntimeVisibleParameterAnnotations`, `RuntimeInvisibleParameterAnnotations`

    ```
    attribute_length == 1 + length_sum(parameter_annotations)
    ```

  - `RuntimeVisibleTypeAnnotations`, `RuntimeInvisibleTypeAnnotations`

    ```
    attribute_length == 2 + length_sum(annotations)
    ```

  - `AnnotationDefault`

    ```
    attribute_length == length_sum(default_value)
    ```

  - `BoostrapMethods`

    ```
    attribute_length == 2 + 6 * num_bootstrap_methods
    ```

  - `MethodParameters`

    ```
    attribute_length = 1 + 4 * parameters_count
    ```

* The `class` file must not be truncated or have extra bytes at the end.

* The constant pool must satisfy the constraints

Constant Pool Entry|Item Requirements|Description
-------------------|-----------------|-----------
`CONSTANT_Class_info`|`name_index`-->`CONSTANT_Utf8_info`|Because arrays are objects, the opcodes _anewarray_ and _multianewarray_ - but not the opcode _new_ - can reference array "classes" via `CONSTANT_Class_info` structures in the `constant_pool` table. For such array classes, the name of the class is the descriptor of the array type.
`CONSTANT_Fieldref_info`,<br/>`CONSTANT_Methodref_info`,<br/>`CONSTANT_InterfaceMethodref_info`|`class_index`-->`CONSTANT_Class_info`<br/>&&<br/>`name_and_type_index`-->`CONSTANT_NameAndType_info`|The `class_index` item of a `CONSTANT_Methodref_info` structure must be a class type, not an interface type.<br/>The `class_index` item of a `CONSTANT_InterfaceMethodref_info` structure must be an interface type.<br/>The `class_index` item of a `CONSTANT_Fieldref_info` structure may be either a class type or an interface type.<hr/>In a `CONSTANT_Fieldref_info`, the indicated descriptor must be a field descriptor. Otherwise, the indicated descriptor must be a method descriptor.<br/>If the name of the method of a `CONSTANT_Methodref_info` structure begins with a '<' ('\u003c'), then the name must be the special name `<init>`. The return type of such a method must be `void`.
`CONSTANT_String_info`|`string_index`-->`CONSTANT_Utf8_info`|
`CONSTANT_Integer_info`,<br/>`CONSTANT_Float_info`|
`CONSTANT_Long_info`,<br/>`CONSTANT_Double_info`|
`CONSTANT_NameAndType_info`|`name_index`-->`CONSTANT_Utf8_info`<br/>&&<br/>`descriptor_index`-->`CONSTANT_Utf8_info`|
`CONSTANT_Utf8_info`||The `bytes` array contains the bytes of the string.<br/>No bytes may have the value (byte) 0.<br/>No byte may lie in the range (byte) 0xf0 to (byte) 0xff.
`CONSTANT_MethodHandle_info`|1 <= `reference_kind` <= 9|If `reference_kind` == 1 (REF_getField), 2 (REF_getStatic), 3 (REF_putField), or 4 (REF_putStatic), then `reference_index`-->`CONSTANT_Fieldref_info`;<hr/>If `reference_kind` == 5 (REF_invokeVirtual) or 8 (REF_newInvokeSpecial), then `reference_index`-->`CONSTANT_Methodref_info`<hr/>If `reference_kind` == 6 (REF_invokeStatic) or 7 (REF_invokeSpecial), then<br/>if the `class` file version number is less then 52.0, then `reference_index`-->`CONSTANT_Methodref_info`<br/>else `reference_index`-->`CONSTANT_Methodref_info`\|\|`CONSTANT_InterfaceMethodref_info`.<hr/>If `reference_kind` == 9 (REF_invokeInterface), then `reference_index`-->`CONSTANT_InterfaceMethodref_info`<br/><br/><br/>If `reference_kind` == 5 (REF_invokeVirtual), 6 (REF_invokeStatic), 7 (REF_invokeSpecial), or 9 (REF_invokeInterface), then the name of the method represented by a `CONSTANT_Methodref_info` structure or a `CONSTANT_InterfaceMethodref_info` structure must not be `<init>` or `<clinit>`.<hr/>If `reference_kind` == 8 (REF_newInvokeSpecial), the name of the method represented by a `CONSTANT_Methodref_info` structure must be `<init>`.

# Constraints on Java Virtual Machine Code
The code for a method, instance initialization method, or class or interface
initialization method is stored in the code array of the `Code` attribute
of a `method_info` structure of a `class` file. This section describes the
constraints associated with the contents of the `Code_attribute` structure.

## Static Constraints
The static constraints on the code in a `class` file specify
how Java Virtual Machine instructions must be laid out in the `code` array
and what the operands of individual instructions must be.

The static constraints on the instructions in the code array are as follows:
* Only instances of the instructions documented in [Instructions](https://github.com/donizyo/Cruiser/wiki/Instruction-Set#Instructions) may appear in the `code` array. Instances of instructions using the reserved opcodes or any opcodes not documented in this specification must not appear in the `code` array.

  If the `class` file version number is 51.0 or above, then neither the _jsr_ opcode nor the _jsr\_w_ opcode may appear in the code array.

* The opcode of the first instruction in the `code` array begins at index 0.
* For each instruction in the `code` array except the last, the index of the opcode of the next instruction equals the index of the opcode of the current instruction plus the length of that instruction, including all its opearands.

  The _wide_ instruction is treated like any other instruction for these purposes; the opcode specifying the opearation that a _wide_ instruction is to modify is treated as one of the operands of that _wide_ instruction. The opcode must never be directly reachable by the computation.

* The last byte of the last instruction in the code array must be the byte at index `code_length - 1`.

  The static constraints on the operands of instructions in the `code` array are as follows:
* The target of each jump and branch instruction (_jsr_, _jsr\_w_, _goto_, _goto\_w_, _ifeq_, _ifne_, _ifle_, _iflt_, _ifge_, _ifgt_, _ifnull_, _ifnonnull_, _if\_icmpeq_, _if\_icmpne_, _if\_icmple_, _if\_icmplt_, _if\_icmpge_, _if\_icmpgt_, _if\_acmpeq_, _if\_acmpne_) must be the opcode of an instruction within this method.

  The target of a jump or branch instruction must never be the opcode used to specify the operation to be modified by a _wide_ instruction; a jump or branch target may be the _wide_ instruction itself.

* Each target, including the default, of each _tableswitch_ instruction must be the opcode of an instruction within this method.

  Each _tableswitch_ instruction must have a number of entries in its jump table that is consistent with the value of its _low_ and _high_ jump table opearnds, and its _low_ value must be less than or equal to its _high_ value.

  No target of a _tableswitch_ instruction may be the opcode use to specify the operation to be modified by a _wide_ instruction; a _tableswitch_ target may be a _wide_ instruction itself.

* Each target, including the default, of each _lookupswitch_ instruction must be the opcode of and instruction within this method.

  Each _lookupswitch_ instruction must have a number of _match-offset_ pairs that is consistent with the value of its _nparis_ operand. The _match-offset_ pairs must be sorted in increasing numerical order by signed match value.

No target of a _lookupswitch_ instruction may be the opcode used to specify the operation to be modified by a _wide_ instruction; a _lookupswitch_ target may be a _wide_ instruction itself.

* The operand of each _ldc_ instruction and each _ldc\_w_ instruction must be a valid index into the `constant_pool` table. The constant pool entry referenced by that index must be of type:
  - `CONSTANT_Integer`, `CONSTANT_Float`, or `CONSTANT_String`, if the `class` file version number is less than 49.0
  - `CONSTANT_Integer`, `CONSTANT_Float`, `CONSTANT_String`, or `CONSTANT_Class`, if the `class` file version number is 49.0 or 50.0.
  - `CONSTANT_Integer`, `CONSTANT_Float`, `CONSTANT_String`, `CONSTANT_Class`, `CONSTANT_MethodType`, or `CONSTANT_MethodHandle`, if the `class` file version number is 51.0 or above.

* The operands of each _ldc2\_w_ instruction must represent a valid index into the `constant_pool` table. The constant pool entry referenced by that index must be of type `CONSTANT_Long` or `CONSTANT_Double`.

The subsequent constant pool index must also be a valid index into the constant pool, and the constant pool entry at that index must not be used.

* The operands of each _getfield_, _putfield_, _getstatic_, and _putstatic_ instruction must represent a valid index into the `constant_pool` table. The constant pool entry referenced by that index must of type `CONSTANT_Fieldref`.

* The _indexbyte_ operands of each _invokevirtual_

## Structural Constraints