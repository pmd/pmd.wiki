:warning: This page is outdated. Please refer to [ PMD 7 Tracking Issue #3898 ](https://github.com/pmd/pmd/issues/3898) for the current status.

---

> This is WIP detailed doc about individual AST changes.

# TOC

* [Annotations](#annotations)
  * [Annotation nesting](#annotation-nesting)

* [Types](#types)
  * [Type and ReferenceType](#type-and-referencetype)
  * [Array changes](#array-changes)
  * [ClassOrInterfaceType nesting](#classorinterfacetype-nesting)
  * [TypeArgument and WildcardType](#typeargument-and-wildcardtype)

* [Declarations](#declarations)
  * [Import and package declarations](#import-and-package-declarations)
  * [Modifier lists](#modifier-lists)
  * [Flattened body declarations](#flattened-body-declarations)
  * [Module declarations](#module-declarations)
  * todo: new node for anonymous class

* [Method and constructor declarations](#method-and-constructor-declarations)
  * [Method and constructor declarations](#method-grammar-simplification)
  * [Formal parameters](#formal-parameters)
  * [New node for explicit receiver parameter](#new-node-for-explicit-receiver-parameter)
  * [Varargs](#varargs)
  * [Add void type node to replace ResultType](#add-void-type-node-to-replace-resulttype)

* [Statements](#statements)
  * TODO:
    * statements are flattened (no BlockStatement, Statement nodes)
    * new node for ForeachStatement
    * New nodes for ExpressionStatement, LocalClassStatement
  * [Improve try-with-resources grammar](#improve-try-with-resources-grammar)

* [Expressions](#expressions)
  * TODO:
    * Literals
    * Method calls, constructor call, array allocation
    * Field access, array access, variable access
    * this/super expression
    * TypeExpression
    * ...
  * [Binary operators are left-recursive](#binary-operators-are-left-recursive)
  * [Merge unary expressions](#merge-unary-expressions)

## Annotations


* What: Annotations are consolidated into a single node. SingleMemberAnnotation, NormalAnnotation and MarkerAnnotation are removed in favour of Annotation. The Name node is removed, replaced by a ClassOrInterfaceType.
* Why: Those different node types implement a syntax-only distinction, that only makes semantically equivalent annotations have different possible representations. For example, `@A` and `@A()` are semantically equivalent, yet they were parsed as MarkerAnnotation resp. NormalAnnotation. Similarly, `@A("")` and `@A(value="")` were parsed as SingleMemberAnnotation resp. NormalAnnotation. This also makes parsing much simpler. The nested ClassOrInterface type is used to share the disambiguation logic.
* [#2282 [java] Use single node for annotations](https://github.com/pmd/pmd/pull/2282)

<table>
<tr><th>Code</th><th>Old AST</th><th>New AST</th></tr>
<tr><td>

``` java
@A
```

</td><td>

```js
+ Annotation
  + MarkerAnnotation
    + Name "A"
```

</td><td>

```js
+ Annotation
  + ClassOrInterfaceType "A"
```

</td></tr>
<tr><td>


```java
@A()
```

</td>
<td>

```js
+ Annotation
  + NormalAnnotation
    + Name "A"
```

</td>
<td>

```js
+ Annotation "A"
  + ClassOrInterfaceType "A"
  + AnnotationMemberList
```

</td>
</tr>
<tr><td>


```java
@A(value="v")
```

</td>
<td>

```js
+ Annotation
  + NormalAnnotation
    + Name "A"
    + MemberValuePairs
      + MemberValuePair "value"
        + MemberValue
          + PrimaryExpression
            + PrimaryPrefix
              + Literal '"v"'
```

</td>
<td>

```js
+ Annotation "A"
  + ClassOrInterfaceType "A"
  + AnnotationMemberList
    + MemberValuePair "value" [@Shorthand=false()]
      + StringLiteral '"v"'
```

</td>
</tr>
<tr><td>


```java
@A("v")
```

</td>
<td>

```js
+ Annotation
  + SingleMemberAnnotation
    + Name "A"
    + MemberValue
      + PrimaryExpression
        + PrimaryPrefix
          + Literal '"v"'
```

</td>
<td>

```js
+ Annotation "A"
  + ClassOrInterfaceType "A"
  + AnnotationMemberList
    + MemberValuePair "value" [@Shorthand=true()]
      + StringLiteral '"v"'
```

</td>
</tr>

<tr><td>


```java
@A(value="v", on=true)
```

</td>
<td>

```js
+ Annotation
  + NormalAnnotation
    + Name "A"
    + MemberValuePairs
      + MemberValuePair "value"
        + MemberValue
          + PrimaryExpression
            + PrimaryPrefix
              + Literal '"v"'
      + MemberValuePair "on"
        + MemberValue
          + PrimaryExpression
            + PrimaryPrefix
              + Literal
                + BooleanLiteral [@True=true()]
```

</td>
<td>

```js
+ Annotation "A"
  + ClassOrInterfaceType "A"
  + AnnotationMemberList
    + MemberValuePair "value" [@Shorthand=false()]
      + StringLiteral '"v"'
    + MemberValuePair "on"
      + BooleanLiteral [@True=true()]
```

</td>
</tr>
</table>


### Annotation nesting

* What: Annotations are now nested within the node, to which they are applied to. E.g. if a method is annotated, the Annotation node is now a child of a ModifierList, inside the MethodDeclaration.
* Why: Fixes a lot of inconsistencies, where sometimes the annotations were inside the node, and sometimes just somewhere in the parent, with no real structure.
* [#1875 [java] Move annotations inside the node they apply to](https://github.com/pmd/pmd/pull/1875)

<table>
<tr><th>Code</th><th>Old AST</th><th>New AST</th></tr>
<tr><td>

Method

``` java
@A
public void set(int x) { }
```

</td><td>

```
ClassOrInterfaceBodyDeclaration
  + Annotation
    + MarkerAnnotation
      + Name "A"
  + MethodDeclaration
    + ResultType[@Void=true]
    + ...
```

</td><td>

```
MethodDeclaration
  + ModifierList
    + Annotation "A"
  + VoidType
  + ...
```

</td></tr>
<tr><td>

Top-level type declaration

```java
@A class C {}
```

</td>
<td>

```
TypeDeclaration
  + Annotation
    + MarkerAnnotation
      + Name "A"
  + ClassOrInterfaceDeclaration
    + ClassOrInterfaceBody
```

</td>
<td>

```
TypeDeclaration
  + ClassOrInterfaceDeclaration
     + ModifierList
       + Annotation "A"
     + ClassOrInterfaceBody
```

</td>
</tr>
<tr><td>

Cast expression

```java
(@A T.@B S) expr
```

</td><td>

N/A (Parse error)

</td>
<td>

```
CastExpression
  + ClassOrInterfaceType "S"
    + Annotation "B"
    + ClassOrInterfaceType "T"
      + Annotation "A"
  + (Expression `expr`)
```

</td></tr>
<tr><td>

Cast expression with intersection

```java
(@A T & S) expr
```

</td><td>

```
CastExpression
  + MarkerAnnotation "A"
  + ClassOrInterfaceType "T"
  + ClassOrInterfaceType "S"
  + (Expression `expr`)
```
</td>
<td>

```
CastExpression
  + IntersectionType
    + ClassOrInterfaceType "T"
      + Annotation "A"
    + ClassOrInterfaceType "S"
  + (Expression `expr`)
```

Notice `@A` binds to `T`, not `T & S`

</td></tr>
<tr><td>

Constructor call

```java
new @A T()
```

</td><td>

```
AllocationExpression
  + MarkerAnnotation "A"
  + Type
    + ReferenceType
      + ClassOrInterfaceType "T"
  + Arguments
```
</td>
<td>

```
ConstructorCall
  + ClassOrInterfaceType "T"
    + Annotation "A"
  + ArgumentsList
```
</td></tr>

<tr><td>

Array allocation

```java
new @A int[0]
```

</td><td>

```
AllocationExpression
  + MarkerAnnotation "A"
  + Type
    + PrimitiveType "int"
  + ArrayDimsAndInits
    + Expression
      + PrimaryExpression
        + Literal "0"
```
</td>
<td>

```
ArrayAllocation
  + PrimitiveType "int"
    + Annotation "A"
  + ArrayAllocationDims
    + ArrayDimExpr
      + NumericLiteral "0"
```

</td></tr>
<tr><td>

Array type

```java
@A int @B[]
```

</td><td>

N/A (parse error)
</td>
<td>

```
ArrayType
  + PrimitiveType "int"
    + Annotation "A"
  + ArrayTypeDims
    + ArrayTypeDim
      + Annotation "B"
```

Notice `@A` binds to `int`, not `int[]`

</td></tr>
<tr><td>

Type parameters

```java
<@A T, @B S extends @C Object>
```

</td><td>

```
TypeParameters
  + MarkerAnnotation "A"
  + TypeParameter "T"
  + MarkerAnnotation "B"
  + TypeParameter "S"
    + MarkerAnnotation "C"
    + TypeBound
      + ReferenceType
        + ClassOrInterfaceType "Object"
```
</td>
<td>

```
TypeParameters
  + TypeParameter "T"
    + Annotation "A"
  + TypeParameter "S"
    + Annotation "B"
    + ClassOrInterfaceType "Object"
      + Annotation "C"
  
```

* TypeParameter*s* now only can have TypeParameter as a child
* Annotations that apply to the param are *in* the param
* Annotations that apply to the bound are *in* the type
* This removes the need for TypeBound, because annotations are cleanly placed.

</td></tr>

<tr><td>

Enum constants

```java
enum {
 @A E1, @B E2   
}
```

</td><td>

```
EnumBody
  + MarkerAnnotation "A"
  + EnumConstant "E1"
  + MarkerAnnotation "B"
  + EnumConstant "E2"
```
</td>
<td>

```
EnumBody
  + EnumConstant "E1"
    + ModifierList
      + Annotation "A"
    + VariableDeclaratorId "E1"
  + EnumConstant "E2"
    + ModifierList
      + Annotation "B"
    + VariableDeclaratorId "E1"
```

* Annotations are not just randomly in the enum body anymore
</td></tr>


</table>

## Types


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

```
└─ Type (1)
   └─ ReferenceType
      └─ ClassOrInterfaceType "List"
         └─ TypeArguments
            └─ TypeArgument
               └─ ReferenceType (2) 
                  └─ ClassOrInterfaceType "String"
```
<ol>
<li><small>Notice that there is a Type node here, since a local var can have a primitive type</small></li>
<li><small>In contrast, notice that there is no Type here, since only reference types are allowed as type arguments</small></li>
</ol>



</td>
<td>


```
└─ ClassOrInterfaceType "List"
   └─ TypeArguments
      └─ ClassOrInterfaceType "String"

```

<small>ClassOrInterfaceType implements ASTReferenceType, which implements ASTType.</small>

</td>
</tr>
</table>


### Array changes

What: Additional nodes `ArrayType`, `ArrayTypeDim`, `ArrayTypeDims`, `ArrayAllocation`.

Why: Support annotated array types ([#997 Java8 parsing corner case with annotated array types](https://github.com/pmd/pmd/issues/997))
* [#1981 [java] Simplify array allocation expressions](https://github.com/pmd/pmd/pull/1981)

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
└─ Type
   └─ ReferenceType[ @Array = true() ][ @ArrayDepth = 2 ]
      └─ ClassOrInterfaceType
```

</td>
<td>

```
└─ ArrayType[ @ArrayDepth = 2 ]
   ├─ ClassOrInterfaceType
   └─ ArrayDimensions[ @Size = 2 ]
      ├─ ArrayTypeDim
      └─ ArrayTypeDim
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
└─ ArrayType
   ├─ ClassOrInterfaceType
   └─ ArrayDimensions
      ├─ ArrayTypeDim
      │  └─ Annotation[ @AnnotationName = 'Annotation1' ]
      └─ ArrayTypeDim
         └─ Annotation[ @AnnotationName = 'Annotation2' ]
```

</td></tr>
<tr><td>

``` java
new int[2][]
new @Bar int[3][2]
new Foo[] { f, g }
```

</td><td>

```
AllocationExpression
  + PrimitiveType "int"
  + ArrayDimsAndInits
    + Expression
      + PrimaryExpression
        + PrimaryPrefix
          + Literal "2"
AllocationExpression
  + Annotation
    + MarkerAnnotation
      + Name "Bar"
  + PrimitiveType "int"
  + ArrayDimsAndInits
    + Expression
      + PrimaryExpression
        + PrimaryPrefix
          + Literal "3"
    + Expression
      + PrimaryExpression
        + PrimaryPrefix
          + Literal "2"
AllocationExpression
  + ClassOrInterfaceType "Foo"
  + ArrayDimsAndInits
    + ArrayInitializer
      + VariableInitializer
        + Expression
          + PrimaryExpression
            + PrimaryPrefix
              + Name "f"
      + VariableInitializer
        + Expression
          + PrimaryExpression
            + PrimaryPrefix
              + Name "g"
```

</td><td>

```
ArrayAllocation
  + ArrayType
    + PrimitiveType "int"
    + ArrayDimensions
      + ArrayDimExpr
        + NumericLiteral "2"
      + ArrayTypeDim
ArrayAllocation
  + ArrayType
    + PrimitiveType "int"
      + MarkerAnnotation "Bar"
    + ArrayDimensions
      + ArrayDimExpr
        + NumericLiteral "3"
      + ArrayDimExpr
        + NumericLiteral "2"
ArrayAllocation
  + ArrayType
    + ClassOrInterfaceType "Foo"
    + ArrayDimensions
      + ArrayTypeDim
  + ArrayInitializer
    + VariableAccess "f"
    + VariableAccess "g"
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


## Declarations

### Import and Package declarations

* What: Remove the Name node in imports and package declaration nodes.
* Why: Name is a TypeNode, but it's equivalent to AmbiguousName in that it describes nothing about what it represents. The name in an import may represent a method name, a type name, a field name... It's too ambiguous to treat in the parser and could just be the image of the import, or package, or module.
* [#1888 [java] Remove Name nodes in Import- and PackageDeclaration](https://github.com/pmd/pmd/pull/1888)

<table>
<tr><th>Code</th><th>Old AST</th><th>New AST</th></tr>
<tr><td>

``` java
import java.util.ArrayList;
import static java.util.Comparator.reverseOrder;
import java.util.*;
```

</td><td>

```
ImportDeclaration
  + Name "java.util.ArrayList"
ImportDeclaration[@Static=true()]
  + Name "java.util.Comparator.reverseOrder"
ImportDeclaration[@ImportOnDemand=true()]
  + Name "java.util"
```

</td><td>

```
ImportDeclaration "java.util.ArrayList"
ImportDeclaration[@Static=true()] "java.util.Comparator.reverseOrder"
ImportDeclaration[@ImportOnDemand=true()] "java.util"
```

</td></tr>
<tr><td>

``` java
package com.example.tool;
```

</td>
<td>

```
PackageDeclaration
  + Name "com.example.tool"
```

</td>
<td>

```
PackageDeclaration "com.example.tool"
+ ModifierList
```

</td></tr>
</table>

### Modifier lists

* What: AccessNode is now based on a node: ModifierList. That node represents modifiers occurring before
a declaration. It provides a flexible API to query modifiers, both explicit and implicit. All declaration
nodes now have such a modifier list, even if it's implicit (no explicit modifiers).
* Why: AccessNode gave a lot of irrelevant methods to its subtypes. E.g. `ASTFieldDeclaration::isSynchronized`
makes no sense. Now, these irrelevant methods don't clutter the API. The API of ModifierList is both more
general and flexible
* See [#2259 [java] Rework AccessNode](https://github.com/pmd/pmd/pull/2259)


<table>
<tr><th>Code</th><th>Old AST</th><th>New AST</th></tr>
<tr><td>

Method

``` java
@A
public void set(final int x, int y) { }
```

</td><td>

```
ClassOrInterfaceBodyDeclaration
  + Annotation
    + MarkerAnnotation
      + Name "A"
  + MethodDeclaration[@Public = true()]
    + ResultType[@Void=true]
    + MethodDeclarator
      + FormalParameters
        + FormalParameter[@Final = true()]
          + VariableDeclaratorId "x"
        + FormalParameter[@Final = false()]
          + VariableDeclaratorId "y"
```

</td><td>

```
MethodDeclaration
  + ModifierList[@Modifiers=("public")]
    + Annotation "A"
  + VoidType
  + FormalParameters
    + FormalParameter
      + ModifierList[@Modifiers=("final")]
      + VariableDeclaratorId "x"
    + FormalParameter
      + ModifierList[@Modifiers=()]
      + VariableDeclaratorId "y"
```

</td></tr>
<tr><td>

Top-level type declaration

```java
public @A class C {}
```

</td>
<td>

```
TypeDeclaration
  + Annotation
    + MarkerAnnotation
      + Name "A"
  + ClassOrInterfaceDeclaration[@Public=true()]
    + ClassOrInterfaceBody
```

</td>
<td>

```
TypeDeclaration
  + ClassOrInterfaceDeclaration
     + ModifierList[@Modifiers=("public")]
       + MarkerAnnotation "A"
     + ClassOrInterfaceBody
```

</td>
</tr>

</table>

### Flattened body declarations

* What: Removes ClassOrInterfaceBodyDeclaration, TypeDeclaration, and AnnotationTypeMemberDeclaration.
  These were unnecessary since annotations are nested (see above [Annotation nesting](#annotation-nesting)).
* Why: This flattens the tree, makes it less verbose and simpler.
* [#2300 [java] Flatten body declarations](https://github.com/pmd/pmd/pull/2300)

<table>
<tr><th>Code</th><th>Old AST</th><th>New AST</th></tr>
<tr><td>

```java
public class Flat {
    private int f;
}
```

</td><td>

```
└─ CompilationUnit
   └─ TypeDeclaration
      └─ ClassOrInterfaceDeclaration[ @SimpleName = 'Flat' ]
         └─ ClassOrInterfaceBody
            └─ ClassOrInterfaceBodyDeclaration
               └─ FieldDeclaration
                  ├─ Type
                  │  └─ PrimitiveType
                  └─ VariableDeclarator
                     └─ VariableDeclaratorId[ @VariableName = 'f' ]
```

</td><td>

```
└─ CompilationUnit
   └─ ClassOrInterfaceDeclaration[ @SimpleName = 'Flat' ]
      ├─ ModifierList
      └─ ClassOrInterfaceBody
         └─ FieldDeclaration
            ├─ ModifierList
            ├─ PrimitiveType
            └─ VariableDeclarator
               └─ VariableDeclaratorId[ @VariableName = 'f' ]
```

</td></tr>
<tr><td>

```java
public @interface FlatAnnotation {
    String value() default "";
}
```

</td><td>

```
└─ CompilationUnit
   └─ TypeDeclaration
      └─ AnnotationTypeDeclaration
         └─ AnnotationTypeBody
            └─ AnnotationTypeMemberDeclaration
               └─ AnnotationMethodDeclaration
                  ├─ Type
                  │  └─ ReferenceType
                  │     └─ ClassOrInterfaceType
                  └─ DefaultValue
                     └─ MemberValue
                        └─ PrimaryExpression
                           └─ PrimaryPrefix
                              └─ Literal
```

</td><td>

```
└─ CompilationUnit
   └─ AnnotationTypeDeclaration
      ├─ ModifierList
      └─ AnnotationTypeBody
         └─ MethodDeclaration
            ├─ ModifierList
            ├─ ClassOrInterfaceType
            ├─ FormalParameters
            └─ DefaultValue
               └─ StringLiteral
```

</td></tr>
</table>

### Module declarations

* What: Removes the generic Name node and uses instead ClassOrInterfaceType where appropriate. Also
  uses specific node types for different directives (requires, exports, uses, provides).
* Why: Simplify queries, support type resolution
* [#3890 [java] Improve module grammar](https://github.com/pmd/pmd/pull/3890)

<table>
<tr><th>Code</th><th>Old AST</th><th>New AST</th></tr>
<tr><td>

``` java
open module com.example.foo {
    requires com.example.foo.http;
    requires java.logging;
    requires transitive com.example.foo.network;

    exports com.example.foo.bar;
    exports com.example.foo.internal to com.example.foo.probe;

    uses com.example.foo.spi.Intf;

    provides com.example.foo.spi.Intf with com.example.foo.Impl;
}
```

</td><td>

```
└─ CompilationUnit
   └─ ModuleDeclaration[ @Image = 'com.example.foo' ][ @Open = true() ]
      ├─ ModuleDirective[ @Type = 'REQUIRES' ]
      │  └─ ModuleName[ @Image = 'com.example.foo.http' ]
      ├─ ModuleDirective[ @Type = 'REQUIRES' ]
      │  └─ ModuleName[ @Image = 'java.logging' ]
      ├─ ModuleDirective[ @Type = 'REQUIRES' ][ @RequiresModifier = 'TRANSITIVE' ]
      │  └─ ModuleName[ @Image = 'com.example.foo.network' ]
      ├─ ModuleDirective[ @Type = 'EXPORTS' ]
      │  └─ Name[ @Image = 'com.example.foo.bar' ]
      ├─ ModuleDirective[ @Type = 'EXPORTS' ]
      │  ├─ Name[ @Image = 'com.example.foo.internal' ]
      │  └─ ModuleName[ @Image = 'com.example.foo.probe' ]
      ├─ ModuleDirective[ @Type = 'USES' ]
      │  └─ Name[ @Image = 'com.example.foo.spi.Intf' ]
      └─ ModuleDirective[ @Type = 'PROVIDES' ]
         ├─ Name[ @Image = 'com.example.foo.spi.Intf' ]
         └─ Name[ @Image = 'com.example.foo.Impl' ]
```

</td>
<td>

```
└─ CompilationUnit
   └─ ModuleDeclaration[ @Name = 'com.example.foo' ][ @Open = true() ]
      ├─ ModuleName[ @Name = 'com.example.foo' ]
      ├─ ModuleRequiresDirective
      │  └─ ModuleName[ @Name = 'com.example.foo.http' ]
      ├─ ModuleRequiresDirective
      │  └─ ModuleName[ @Name = 'java.logging' ]
      ├─ ModuleRequiresDirective[ @Transitive = true ]
      │  └─ ModuleName[ @Name = 'com.example.foo.network' ]
      ├─ ModuleExportsDirective[ @PackageName = 'com.example.foo.bar' ]
      ├─ ModuleExportsDirective[ @PackageName = 'com.example.foo.internal' ]
      │  └─ ModuleName [ @Name = 'com.example.foo.probe' ]
      ├─ ModuleUsesDirective
      │  └─ ClassOrInterfaceType[ pmd-java:typeIs("com.example.foo.spi.Intf") ]
      └─ ModuleProvidesDirective
         ├─ ClassOrInterfaceType[ pmd-java:typeIs("com.example.foo.spi.Intf") ]
         └─ ClassOrInterfaceType[ pmd-java:typeIs("com.example.foo.Impl") ]
```

</td></tr>
</table>

## Method and Constructor declarations

### Method grammar simplification

* What: Simplify and align the grammar used for method and constructor declarations. The methods in an annotation
type are now also method declarations.
* Why: The method declaration had an nested node "MethodDeclarator", which was not available for constructor
declarations. This made it difficult to write rules, that concern both methods and constructors without
explicitly differentiate between these two.
* [#2034 [java] Align method and constructor declaration grammar](https://github.com/pmd/pmd/pull/2034)

<table>
<tr><th>Code</th><th>Old AST</th><th>New AST</th></tr>
<tr><td>

``` java
public class Sample {
    public Sample(int arg) throws Exception {
        super();
        greet(arg);
    }
    public void greet(int arg) throws Exception {
        System.out.println("Hello");
    }
}
```

</td><td>

```
ConstructorDeclaration "Sample"
  + FormalParameters
    + FormalParameter ...
  + NameList
    + Name "Exception"
  + ExplicitConstructorInvocation
    + Arguments
  + BlockStatement
    + Statement ...
MethodDeclaration
  + ResultType
  + MethodDeclarator "greet"
    + FormatParameters
      + FormalParameter ...
  + NameList
    + Name "Exception"
  + Block
    + BlockStatement
      + Statement ...
```

</td>
<td>

```
ConstructorDeclaration "Sample"
  + ModifierList
  + FormalParameters
    + FormalParameter ...
  + ThrowsList
    + ClassOrInterfaceType ...
  + Block
    + ExplicitConstructorInvocation
      + ArgumentList
    + ExpressionStatement
MethodDeclaration "greet"
  + ModifierList
  + VoidType
  + FormalParameters
    + FormalParameter ...
  + ThrowsList
    + ClassOrInterfaceType ...
  + Block
    + ExpressionStatement
```

</td></tr>
<tr><td>

``` java
public @interface MyAnnotation {
    int value() default 1;
}
```

</td><td>

```
AnnotationTypeDeclaration "MyAnnotation"
  + AnnotationTypeBody
    + AnnotationTypeMemberDeclaration
      + AnnotationMethodDeclaration "value"
        + Type ...
        + DefaultValue ...
```

</td><td>

```
AnnotationTypeDeclaration "MyAnnotation"
  + AnnotationTypeBody
    + AnnotationTypeMemberDeclaration
      + MethodDeclaration
        + ModifierList
        + PrimitiveType
        + FormalParameters ...
        + DefaultValue ...
```

</td></tr>
</table>



### Formal parameters

* What: Use FormalParameter only for method and constructor declaration. Lambdas use LambdaParameter, catch clauses use CatchParameter
* Why: FormalParameter's API is different from the other ones. 
  * FormalParameter must mention a type node.
  * LambdaParameter can be inferred
  * CatchParameter cannot be varargs
  * CatchParameter can have multiple exception types (a UnionType now)

<table>
<tr><th>Code</th><th>Old AST</th><th>New AST</th></tr>
<tr><td>

``` java
try {

} catch (@A IOException | IllegalArgumentException e) {

}
```

</td><td>

```
TryStatement
  + Block
  + CatchStatement
    + FormalParameter
      + Annotation "A"
      + Type
        + ReferenceType
          + ClassOrInterfaceType "IOException"
      + Type
        + ReferenceType
          + ClassOrInterfaceType "IllegalArgumentException"
      + VariableDeclaratorId
    + Block
```

</td>
<td>

```
TryStatement
  + Block
  + CatchClause
    + CatchParameter
      + ModifierList
        + Annotation "A"
      + UnionType
        + ClassOrInterfaceType "IOException"
        + ClassOrInterfaceType "IllegalArgumentException"
      + VariableDeclaratorId
    + Block
```

</td></tr>
<tr><td>

``` java
(a, b) -> {}
c -> {} 
(@A var d) -> {}
(@A int e) -> {}
```

</td><td>

```
Expression
  + PrimaryExpression
    + PrimaryPrefix
      + LambdaExpression
        + VariableDeclaratorId "a"
        + VariableDeclaratorId "b"
        + Block

Expression
  + PrimaryExpression
    + PrimaryPrefix
      + LambdaExpression
        + VariableDeclaratorId "c"
        + Block


Expression
  + PrimaryExpression
    + PrimaryPrefix
      + LambdaExpression
        + FormalParameters
          + FormalParameter
            + Annotation "A"
              + ...
            + VariableDeclaratorId "d"
        + Block

        
Expression
  + PrimaryExpression
    + PrimaryPrefix
      + LambdaExpression
        + FormalParameters
          + FormalParameter
            + Annotation "A"
              + ...
            + Type
              + PrimitiveType
            + VariableDeclaratorId "e"
        + Block
```

</td><td>

```
LambdaExpression
  + LambdaParameters
    + LambdaParameter
      + ModifierList
      + VariableDeclaratorId "a"
    + LambdaParameter
      + ModifierList
      + VariableDeclaratorId "b"
  + Block

+ LambdaExpression
  + LambdaParameters
    + LambdaParameter
      + ModifierList
      + VariableDeclaratorId "c"
  + Block


LambdaExpression
  + LambdaParameters
    + LambdaParameter
      + ModifierList
        + Annotation "A"
      + VariableDeclaratorId "d"
  + Block

LambdaExpression
  + LambdaParameters
    + LambdaParameter
      + ModifierList
        + Annotation "A"
      + PrimitiveType "int"
      + VariableDeclaratorId "e"
  + Block
```

</td></tr>
</table>



### New node for explicit receiver parameter
* What: A separate node type `ReceiverParameter` is introduced to differentiate it from formal parameters.
* Why: A receiver parameter is not a formal parameter, even though it looks like one: it doesn't declare a variable,
and doesn't affect the arity of the method or constructor. It's so rarely used that giving it its own node avoids
matching it by mistake and simplifies the API and grammar of the ubiquitous FormalParameter and VariableDeclaratorId.
* [#1980 [java] Separate receiver parameter from formal parameter](https://github.com/pmd/pmd/pull/1980)

<table>
<tr><th>Code</th><th>Old AST</th><th>New AST</th></tr>
<tr><td>

``` java
(@A Foo this, Foo other)
```

</td><td>

```
FormalParameters[@ParameterCount = 1]
  + FormalParameter[@ReceiverParameter=true()]
    + ClassOrInterfaceType
       + Annotation "A"
    + VariableDeclaratorId[@Image="this", @ReceiverParameter=true()]
  + FormalParameter
    + ClassOrInterfaceType
    + VariableDeclaratorId "other"
```

</td><td>

```
FormalParameters[@ParameterCount = 1]
  + ReceiverParameter
    + ClassOrInterfaceType
       + Annotation "A"
  + FormalParameter
    + ModifierList
    + ClassOrInterfaceType
    + VariableDeclaratorId "other"
```


</td></tr>
</table>



### Varargs

* What: parse the varargs ellipsis as an ArrayType
* Why: this improves regularity of the grammar, and allows type annotations to be added to the ellipsis

<table>
<tr><th>Code</th><th>Old AST</th><th>New AST</th></tr>
<tr><td>

``` java
(int... is)
```

</td><td>

```
+ FormalParameter[ @Varargs = true() ]
  + Type
    + PrimitiveType "int"
  + VariableDeclaratorId "is"
```

</td>
<td>

```
+ FormalParameter[ @Varargs = true() ]
  + ArrayType
    + PrimitiveType "int"
    + ArrayDimensions
      + ArrayTypeDim[ @Varargs = true() ]
  + VariableDeclaratorId "is"
```

</td></tr>
<tr><td>

``` java
(int @A ... is)
```

</td><td>

n/a (parse error)

</td>
<td>

```
+ FormalParameter[ @Varargs = true() ]
  + ModifierList
  + ArrayType
    + PrimitiveType "int"
    + ArrayDimensions
      + ArrayTypeDim[ @Varargs = true() ]
        + Annotation "A"
  + VariableDeclaratorId "is"
```

</td></tr>

<tr><td>

``` java
(int[]... is)
```

</td><td>


```
+ FormalParameter[ @Varargs = true() ]
  + ModifierList
  + Type
    + ReferenceType
      + PrimitiveType "int"
  + VariableDeclaratorId "is"
```

</td>
<td>

```
+ FormalParameter[ @Varargs = true() ]
  + ModifierList
  + ArrayType
    + PrimitiveType "int"
    + ArrayDimensions
      + ArrayTypeDim
      + ArrayTypeDim[ @Varargs = true() ]
        + Annotation "A"
  + VariableDeclaratorId "is"
```

</td></tr>
</table>


### Add void type node to replace ResultType

* What: Add a VoidType node to replace ResultType.
* Why: This means we don't need the ResultType wrapper when the method is not void, and the result type node is never null.
* [[java] Add void type node to replace ResultType #2715](https://github.com/pmd/pmd/pull/2715)

<table>
<tr><th>Code</th><th>Old AST</th><th>New AST</th></tr>
<tr><td>

```java
void foo();
```

</td><td>

```
└─ MethodDeclaration
   └─ ResultType[@Void=true()]
   └─ MethodDeclarator
      └─ FormalParameters
```

</td><td>

```
└─ MethodDeclaration
   └─ ModifierList
   └─ VoidType
   └─ FormalParameters

```

</td></tr>
<tr><td>

```java
int foo();
```

</td><td>

```
└─ MethodDeclaration
   └─ ResultType[@Void=false()]
      └─ Type
         └─ PrimitiveType
   └─ MethodDeclarator
      └─ FormalParameters
```

</td><td>

```
└─ MethodDeclaration
   └─ ModifierList
   └─ PrimitiveType
   └─ FormalParameters

```

</td></tr>
</table>



## Statements


### Improve try-with-resources grammar
* What: The AST representation of a try-with-resources statement has been simplified.
  It uses now LocalVariableDeclaration unless it is a concise try-with-resources grammar.
* Why: Simpler integration try-with-resources into symboltable and type resolution.
* [#1897 [java] Improve try-with-resources grammar](https://github.com/pmd/pmd/pull/1897)

<table>
<tr><th>Code</th><th>Old AST</th><th>New AST</th></tr>
<tr><td>

``` java
try (InputStream in = new FileInputStream(); OutputStream out = new FileOutputStream();) { }
```

</td><td>

```
TryStatement
  + ResourceSpecification
    + Resources
      + Resource
        + Type
          + ReferenceType
            + ClassOrInterfaceType "InputStream"
        + VariableDeclaratorId "in"
        + Expression
          + ...
      + Resource
        + Type
          + ReferenceType
            + ClassOrInterfaceType "OutputStream"
        + VariableDeclaratorId "in"
        + Expression
          + ...
```

</td><td>

```
TryStatement
  + ResourceList[@TrailingSemiColon=true()]
    + Resource[@ConciseResource=false()]
      + LocalVariableDeclaration
        + ModifierList
        + Type
        + VariableDeclarator
          + VariableDeclaratorId "in"
          + ConstructorCall
            + ClassOrInterfaceType
            + ArgumentList
    + Resource[@ConciseResource=false()]
      + LocalVariableDeclaration
        + ModifierList
        + Type
        + VariableDeclarator
          + VariableDeclaratorId "in"
          + ConstructorCall
            + ClassOrInterfaceType
            + ArgumentList

```

</td></tr>
<tr><td>

``` java
InputStream in = new FileInputStream();
try (in) {}
```

</td><td>

```
TryStatement
  + ResourceSpecification
    + Resources
      + Resource
        + Name "in"
```

</td><td>

```
TryStatement
  + ResourceList[@TrailingSemiColon=false()]
    + Resource[@ConciseResource=true()]
      + VariableAccess[@VariableName='in']
```

</td></tr>
</table>

## Expressions


### Merge unary expressions

* What: Merge AST nodes for postfix and prefix expressions into the single UnaryExpression node. The merged nodes are:
  * PreIncrementExpression
  * PreDecrementExpression
  * UnaryExpression
  * UnaryExpressionNotPlusMinus
* Why: Those nodes were asymmetric, and inconsistently nested within UnaryExpression. By definition they're all unary, so that using a single node is appropriate. 
* [#1890 [java] Merge different increment/decrement expressions](https://github.com/pmd/pmd/pull/1890)
* [#2155 [java] Merge prefix/postfix expressions into one node](https://github.com/pmd/pmd/pull/2155)

<table>
<tr><th>Code</th><th>Old AST</th><th>New AST</th></tr>
<tr><td>

``` java
++a;
--b;
c++;
d--;
```

</td><td>

```
StatementExpression
  + PreIncrementExpression
    + PrimaryExpression
      + PrimaryPrefix
        + Name "a"
StatementExpression
  + PreDecrementExpression
    + PrimaryExpression
      + PrimaryPrefix
        + Name "b"
StatementExpression
  + PostfixExpression "++"
    + PrimaryExpression
      + PrimaryPrefix
        + Name "c"
StatementExpression
  + PostfixExpression "--"
    + PrimaryExpression
      + PrimaryPrefix
        + Name "d"
```

</td><td>

```
StatementExpression
  + UnaryExpression[@Prefix=true()][@Operator="++"]
    + VariableAccess "a"
StatementExpression
  + UnaryExpression[@Prefix=true()][@Operator="--"]
    + VariableAccess "b"
StatementExpression
  + UnaryExpression[@Prefix=false()][@Operator="++"]
    + VariableAccess "c"
StatementExpression
  + UnaryExpression[@Prefix=false()][@Operator="--"]
    + VariableAccess "d"
```

</td></tr>
<tr><td>

``` java
~a
+a
```

</td><td>

```
UnaryExpression[@Image=null]
  + UnaryExpressionNotPlusMinus[@Image="~"]
    + PrimaryExpression
      + PrimaryPrefix
        + Name "a"

UnaryExpression[@Image="+"]
  + PrimaryExpression
    + PrimaryPrefix
      + Name "a"
```

</td><td>

```
+ UnaryExpression[@Operator="~"]
  + VariableAccess "a"

+ UnaryExpression[@Operator="+"]
  + VariableAccess "a"
```

</td></tr>
</table>


### Binary operators are left-recursive
* What: For each operator, there were separate AST nodes (like AdditiveExpression, AndExpression, ...).
These are now unified into a `InfixExpression`, which gives access to the operator via `getOperator()`
and to the operands (`getLhs()`, `getRhs()`). Additionally, the resulting AST is not flat anymore,
but a more structured tree.
* Why: Having different AST node types doesn't add information, that the operator doesn't already provide.
The new structure as a result, that the expressions are now parsed left recursive, makes the AST more JLS-like.
This makes it easier for the type mapping algorithms. It also provides the information, which operands are
used with which operator. This information was lost if more than 2 operands where used and the tree was
flattened with PMD 6.
* [#1979 [java] Make binary operators left-recursive](https://github.com/pmd/pmd/pull/1979)

<table>
<tr><th>Code</th><th>Old AST</th><th>New AST</th></tr>
<tr><td>

``` java
int i = 1 * 2 * 3 % 4;
```

</td><td>

```
Expression
  + MultiplicativeExpression "%"
    + PrimaryExpression
      + PrimaryPrefix
        + Literal "1"
    + PrimaryExpression
      + PrimaryPrefix
        + Literal "2"
    + PrimaryExpression
      + PrimaryPrefix
        + Literal "3"
    + PrimaryExpression
      + PrimaryPrefix
        + Literal "4"
```

</td><td>

```
InfixExpression[@Operator='%']
 + InfixExpression[@Operator='*']
   + InfixExpression[@Operator='*']
     + NumericLiteral[@ValueAsInt=1]
     + NumericLiteral[@ValueAsInt=2]
   + NumericLiteral[@ValueAsInt=3]
 + NumericLiteral[@ValueAsInt=4]
```

</td></tr>
</table>
