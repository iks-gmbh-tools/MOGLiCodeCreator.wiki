
### TemplateJavaUtility v 1.0.0

Method List

_

public static boolean **isPrimitiveType**(java.lang.String clazz)

_

public static boolean **isPrimitiveTypeWrapper**(java.lang.String clazz)

_

public static boolean **isImmutableClass(java.lang.String clazz)

_

public static java.lang.String **getSimpleClassName**(java.lang.String clazz)

Returns:

simple name of class, e.g. org.joda.time.DateTime -> DateTime

_

public static java.util.List<java.lang.String> **getSimpleClassName**(java.util.List<java.lang.String> classes)

_

public static java.util.HashSet<java.lang.String> **searchForImportClasses**(com.iksgmbh.moglicc.provider.model.standard.ClassDescriptor classDescriptor)

_

public java.lang.String **importStatement**(java.lang.String clazz)

Returns:

Import statement for clazz. For types like "Boolean" no import statement is generated and an empty String returned. For types like "Date", the package "java.util" is added automatically.

_

public static boolean **isFullyQualifiedClassName**(java.lang.String className)

_

public static java.lang.String **getArrayElementType**(java.lang.String javaType)

_

public static boolean **isJavaMetaTypePrimitive**(java.lang.String javaType)

_

public static boolean **isJavaMetaTypeGeneric**(java.lang.String javaType)

_

public static java.lang.String **getCollectionMetaType**(java.lang.String javaType)

_

public static java.lang.String **getCollectionElementType**(java.lang.String javaType)

_

public static boolean **isJavaMetaTypeArray**(java.lang.String javaType)

_

public static boolean **isJavaMetaTypeCollection**(java.lang.String javaType)

_

public static boolean **hasInterface**(java.lang.Class<?> clazz, java.lang.String interfaceToSearch)

Returns:

returns true if clazz is of type interfaceToSearch 

_

 
