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