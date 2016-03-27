# Attributes
Attributes are used in the [ClassFile](https://github.com/donizyo/Cruiser/wiki/ClassFile), [field_info](https://github.com/donizyo/Cruiser/wiki/Fields), [method_info](https://github.com/donizyo/Cruiser/wiki/Methods), and [Code_attribute](https://github.com/donizyo/Cruiser/wiki/Attributes#Code) structures of the class file format.

## Category
The predefined attributes are categorized into 3 groups according to their purpose:

1. **5** attributes are critical to correct interpretation of the class file by the Java Virtual Machine:
    * ConstantValue
    * Code
    * StackMapTable
    * Exceptions
    * BootstrapMethods
2. **12** attributes are critical to correct interpretation of the class file by the class libraries of the Java SE plantform:
    * InnerClasses
    * EnclosingMethod
    * Synthetic
    * Signature
    * RuntimeVisibleAnnotations
    * RuntimeInvisibleAnnotations
    * RuntimeVisibleParameterAnnotations
    * RuntimeInvisibleParameterAnnotations
    * RuntimeVisibleTypeAnntotations
    * RuntimeInvisibleTypeAnnotations
    * AnnotationDefault
    * MethodParameters
3. **6** attributes are not critical to correct interpretation of the class file but are useful for tools:
    * SourceFile
    * SourceDebugExtension
    * LineNumberTable
    * LocalVariableTable
    * LocalVariableTypeTable
    * Deprecated

## Overview
Attribute                           |`class` Version|Java SE Version|Location
------------------------------------|---------------|---------------|--------------------------------------
ConstantValue                       |45.3           |1.0.2          |`field_info`
Code                                |45.3           |1.0.2          |`method_info`
Exceptions                          |45.3           |1.0.2          |`method_info`
SourceFile                          |45.3           |1.0.2          |`ClassFile`
LineNumberTable                     |45.3           |1.0.2          |`Code`
LocalVariableTable                  |45.3           |1.0.2          |`Code`
InnerClasses                        |45.3           |1.1            |`ClassFile`
Synthetic                           |45.3           |1.1            |`ClassFile`,`field_info`,`method_info`
Deprecated                          |45.3           |1.1            |`ClassFile`,`field_info`,`method_info`
EnclosingMethod                     |49.0           |5.0            |`ClassFile`
Signature                           |49.0           |5.0            |`ClassFile`,`field_info`,`method_info`
SourceDebugExtension                |49.0           |5.0            |`ClassFile`
LocalVariableTypeTable              |49.0           |5.0            |`method_info`
RuntimeVisibleAnnotations           |49.0           |5.0            |`ClassFile`,`field_info`,`method_info`
RuntimeInvisibleAnnotations         |49.0           |5.0            |`ClassFile`,`field_info`,`method_info`
RuntimeVisibleParameterAnntations   |49.0           |5.0            |`method_info`
RuntimeInvisibleParameterAnnotations|49.0           |5.0            |`method_info`
AnnotationDefault                   |49.0           |5.0            |`method_info`
StackMapTable                       |50.0           |6              |`Code`
BootstrapMethods                    |51.0           |7              |`ClassFile`
RuntimeVisibleTypeAnnotations       |52.0           |8              |`ClassFile`,`field_info`,`method_info`
RuntimeInvisibleTypeAnnotations     |52.0           |8              |`ClassFile`,`field_info`,`method_info`
MethodParameters                    |52.0           |8              |`method_info`