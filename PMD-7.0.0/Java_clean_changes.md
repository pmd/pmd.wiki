
> This is WIP detailed doc about individual AST changes.

# TOC

* [Array changes](#array-changes)
* [ClassOrInterfaceType nesting](#classorinterfacetype-nesting)
* [TypeArgument and WildcardType](#typeargument-and-wildcardtype)
* [Type and ReferenceType](#type-and-referencetype)

### Array changes

What: Additional nodes `ArrayType`, `ArrayTypeDim`, `ArrayTypeDims`.

Why: Support annotated array types ([#997 Java8 parsing corner case with annotated array types](https://github.com/pmd/pmd/issues/997))

Examples:

<table>
<tr><th>Code</th><th>Old AST</th><th>New AST</th></tr>
<tr><td>

```java
String[][] myArray;
```

</td>
<td>

```
Type
  + ReferenceType[@Array=true()][@ArrayDepth=2]
    + ClassOrInterfaceType
```

</td>
<td>

```
ArrayType[@ArrayDepth=2]
  + ClassOrInterfaceType
  + ArrayTypeDims[@Size=2]
    + ArrayTypeDim
    + ArrayTypeDim
```

</td>
</tr>
<tr><td>

```java
String @Annotation1[] @Annotation2[] myArray;
```

</td><td>

n/a (parse error)

</td><td>

```
ArrayType
  + ClassOrInterfaceType
  + ArrayTypeDims
    + ArrayTypeDim
      + MarkerAnnotation "Annotation1"
    + ArrayTypeDim
      + MarkerAnnotation "Annotation2"
```

</td></tr>
</table>

### ClassOrInterfaceType nesting

* What: ClassOrInterfaceType is now left-recursive, and encloses its qualifying type.
* Why: To preserve the position of annotations and type arguments 
  * [#1150 ClassOrInterfaceType AST improvements](https://github.com/pmd/pmd/issues/1150)


<table>
<tr><th>Code</th><th>Old AST</th><th>New AST</th></tr>
<tr><td>

```java
Map.Entry<K,V>
```

</td>
<td>

```
ClassOrInterfaceType "Map.Entry"
   + TypeArguments
     + TypeArgument
       + ReferenceType
         + ClassOrInterfaceType "K"
     + TypeArgument
       + ReferenceType
         + ClassOrInterfaceType "V"
```

</td>
<td>

```
ClassOrInterfaceType "Entry"
   + ClassOrInterfaceType "Map"
   + TypeArguments
     + ClassOrInterfaceType "K"
     + ClassOrInterfaceType "V"

```

</td>
</tr>
<tr><td>

```java
First<K>.Second.Third<V>
```

</td><td>

```
ClassOrInterfaceType "First.Second.Third"
   + TypeArguments
     + TypeArgument
       + ReferenceType
         + ClassOrInterfaceType "K"
   + TypeArguments
     + TypeArgument
       + ReferenceType
         + ClassOrInterfaceType "V"

```

</td><td>

```
ClassOrInterfaceType "Third"
   - ClassOrInterfaceType "Second"
      - ClassOrInterfaceType "First"
          - TypeArguments
             - ClassOrInterfaceType "K"
   - TypeArguments
     - ClassOrInterfaceType "V"
```

</td></tr>
</table>


### TypeArgument and WildcardType

* What: 
   * TypeArgument is removed. Instead, the TypeArguments node contains directly a sequence of Type nodes. To support this, the new node type WildcardType captures the syntax previously parsed as a TypeArgument.
   * The WildcardBounds node is removed. Instead, the bound is a direct child of the WildcardType.
* Why: Because wildcard types are types in their own right, and having a node to represent them skims several levels of nesting off.


<table>
<tr><th>Code</th><th>Old AST</th><th>New AST</th></tr>
<tr><td>

```java
Entry<String, ? extends Node>
```

</td>
<td>

```
ClassOrInterfaceType "Entry"
   + TypeArguments
     + TypeArgument
       + ReferenceType
         + ClassOrInterfaceType "String"
     + TypeArgument[@UpperBound = true()]
       + WildcardBounds
         + ReferenceType
           + ClassOrInterfaceType "Node"
```

</td>
<td>

```
ClassOrInterfaceType "Entry"
   + TypeArguments
     + ClassOrInterfaceType "String"
     + WildcardType[@UpperBound = true()]
       + ClassOrInterfaceType "Node"

```

</td>
</tr>
<tr><td>

```java
List<?>
```

</td>
<td>

```
ClassOrInterfaceType "List"
   + TypeArguments
     + TypeArgument
```

</td>
<td>

```
ClassOrInterfaceType "List"
   + TypeArguments
     + WildcardType
```

</td>
</tr>
</table>

### Type and ReferenceType

* What: those two nodes are turned into interfaces, implemented by concrete syntax nodes. See their javadoc for exactly what nodes implement them.
* Why: 
  * some syntactic contexts only allow reference types, other allow any kind of type. If you want to match all types of a program, then matching Type would be the intuitive solution. But in 6.0.x, it wouldn't have sufficed, since in some contexts, no Type node was pushed, only a ReferenceType
  * Regardless of the original syntactic context, any reference type *is* a type, and searching for ASTType should yield all the types in the tree.
  * Using interfaces allows to abstract behaviour and make a nicer and safer API.


<table>
<tr><th>Code</th><th>Old AST</th><th>New AST</th></tr>
<tr><td>

```java
// in the context of a variable declaration
List<String> strs;
```

</td>
<td>

```java
Type (1)
  + ReferenceType
    + ClassOrInterfaceType "List"
      + TypeArguments
        + TypeArgument
         + ReferenceType (2) 
           + ClassOrInterfaceType "String"
```
<ol>
<li><small>Notice that there is a Type node here, since a local var can have a primitive type</small></li>
<li><small>In contrast, notice that there is no Type here, since only reference types are allowed as type arguments</small></li>
</ol>



</td>
<td>


```java
ClassOrInterfaceType "List"
  + TypeArguments
    + ClassOrInterfaceType "String"

```

<small>ClassOrInterfaceType implements ASTReferenceType, which implements ASTType.</small>

</td>
</tr>
</table>
