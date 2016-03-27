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
Attribute                           |`class` Version|Java SE Version
------------------------------------|---------------|---------------
ConstantValue                       |45.3           |1.0.2
RuntimeInvisibleParameterAnnotations|49.0           |5.0