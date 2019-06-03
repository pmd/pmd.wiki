
# Java AST Changes

## Implementation plan

Goals:
* keep the 7.0.x branch buildable
    *   Branch for the grammar changes: [java-grammar](https://github.com/pmd/pmd/tree/java-grammar),
    [diff](https://github.com/pmd/pmd/compare/pmd/7.0.x...java-grammar)
* identify bottlenecks and remove them to allow as much work to be done in parallel 



Plan:

* Merge all grammar changes into a new branch
  * Changes are detailed below
* Wire-in the processing stages stuff
  * With a temporary hackish implementation, that can be replaced transparently later on with the real thing (which involves changing Ruleset and more stuff)
* Create the AST disambiguation pass using the current symbol table
  * For now the symbol table is not very broken, only usage search is dead but scopes and declarations still work properly
  * This would be a temporary approach with the goal to take easy to grab stuff to remove some easy ambiguous names. Implementation of the new symbol table can proceed in parallel, and when it's done we can switch the implementation of the processing stage transparently.
  * This would be easy to implement using the current implementation.

* Then we can merge the new symbol table and ast changes independently until we have a stable AST structure
* Once we have that, and an OK typeres, we can begin updating rules

Dependency graph (edit it on http://asciiflow.com/):
```
                                       +--------+
                                       | Parser |
                                       +--------+
                                                                                                +------------------+
                                                                                                | New symbol table |
                            Expression                                                          +------------------+
                          & type grammar
                              #1759                                                       Symbol interfaces
                                +                   Temp                                        #1566
                                |                processing                                       +
                                |                  stages                                         |
                                |                    +                                            |
                                |                    |                                 +-----+----------+------+
+---------------------------+   +------------------+ |                                 |     |    |     |      |
|Misc AST changes           |   |                  | |                                 v     v    v     v      v
|                           |   |                  v v                                 +-----+----+-----+------+
|                       +------>+                   Temp                                 Symbol implementations
|                           |   |                 disambig +---------+                            +
|                           |   |                   pass             |                            |
|   Annotation changes? +------>+                    +               |                            v
|                           |   |                    |               |                          Local     +----------+
|                       +------>+                    v               |                      symbol tables            |
|                           |   |                  Typeres           |                            +                  v
|                           |   |                  update            |                            |               Reflective
|                           |   |                    +               |                            |              symbol tables
+---------------------------+   |                    |               |                            |                  +
                                |                    |               |                            v                  |
                                |                    |               +------------------> Real disambig pass         |
                                v                    |                                            +                  |
                      Stable AST structure           |                                            |                  |
                                +                    |                                            |                  |
                                |                    |                                            |                  |
                                |                    |                                            +------>+<---------+
                                +-------->+<---------+                                                    |
                                          |                                                               v
                                          |                                                           More typeres
                                          |                                                           improvements
                                          v
                         +-----+----+------------+---+------+
                         |     |    |     |      |   |      |
                         v     v    v     v      v   v      v
                         +-----+----+-----+------+---+------+

                                     Rule updates

```


## Guidelines

### Identifying abstractions

* The JLS grammar uses productions to denote two separate things
  * To describe the abstract relations between some constructs, eg `Type ::= ReferenceType | PrimitiveType` -> "A type is either a reference or primitive type" 
  * To describe the concrete syntax of code constructs, eg `PrimitiveType ::= int | float | ...` "A primitive type *is written* `int` or `float` or ..."
* While the second type of production mostly should correspond to a node in an AST, the first type would be better rendered by subtyping, which are a more natural way to abstract over stuff in Java.
   * `class ASTPrimitiveType implements ASTType`
   * ASTLocalVariableDeclaration could have a method `ASTType getTypeNode()` which returns a subtype of ASTType
* Our Java grammar is based on some old JLS, which was directly translated to JavaCC without paying attention to the above distinction. Consequently we have nodes like `ASTExpression` or `ASTType` everywhere in ASTs, which are just clutter, and no abstraction whatsoever in the AST.
* Identifying those nodes and turning them into interfaces implemented by the concrete syntax nodes makes trees smaller, easier to navigate, and provides more solid abstractions to work with



## Done

## In progress

*Note: As of 2019-05-06, this describes the work done on the `pr-1759` branch and not on `pmd/7.0.x` and not yet on `java-grammar`.*

**Download and run [this runnable jar](PMD-7.0.0/pmd-ui-fat-7.0.0-SNAPSHOT.jar) to check out the current version**

### Documentation from next_major_development.md

<table border="1"><tr><td>
The documentation that is being pushed to next_major_development.md is in
such frames as a preview.
</td></tr></table>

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


### Expression grammar

  * Make ASTVariableInitializer, ASTExpression, ASTPrimaryExpression, ASTLiteral interfaces
  * Implement [#1661 About operator nodes](https://github.com/pmd/pmd/issues/1661)
  * Introduce new node types:
    * ASTClassLiteral, ASTNumericLiteral, ASTStringLiteral, ASTCharLiteral
      * those divide the work of ASTLiteral, they implement it along with preexisting ASTBooleanLiteral, ASTNullLiteral
    * ASTFieldAccess
      * Only when it has a LHS, e.g. "a.b"
      * Only pushed when we're certain this cannot be a FQCN or type member
    * ASTVariableReference
      * Unqualified reference to a variable
    * ASTAmbiguousName
      * For those names that are *syntactically* ambiguous
      * Most of them aren't semantically ambiguous, even with no auxclasspath, meaning
        they can be rewritten to a more meaningful node (a VariableReference or FieldAccess).
        The attribute AmbiguousName/@SemanticCheck makes a (very simple) disambiguation
        using the current symbol table and other easy to grab stuff:
        * If there's a variable in scope with the name, then it's classified as EXPR
        * Otherwise, if there's a static import with the given name, then it's classified as EXPR
        * Otherwise, if there's an import with the given name, it's classified as TYPE
        * Otherwise, it's classified as AMBIGUOUS
        * Many scenarios where there's no ambiguity without auxclasspath are not covered
        * With an auxclasspath and a proper symbol table, we could reclassify them all

        This is a very simple prototype, any real implementation would use the more precise
        JLS rules and some more heuristics.
        I found that nevertheless, around 90% of syntactically ambiguous names are
        semantically unambiguous using those simple rules (that was observed on several
        large codebases). This is without any auxclasspath support.

    * ASTMethodCall
      * Doesn't use ASTArguments anymore, ASTArgumentsList is enough
    * ASTParenthesizedExpression
    * ASTArrayAccess
    * ASTAssignmentExpression
    * ASTArrayAllocation, ASTConstructorCall
      * those replace ASTAllocationExpression
    * ASTThisExpression, ASTSuperExpression
      * those enclose their qualifier if any
  * Remove unnecessary node types:
    * ASTPrimarySuffix and ASTPrimaryPrefix
      * they're productions, not nodes
    * ASTUnaryExpressionNotPlusMinus
      * Merged into ASTUnaryExpression
    * ASTAssignmentOperator
      * made obsolete by ASTAssignmentExpression
    * ASTArguments
      * To remove it, ASTExplicitConstructorInvocation must be changed too
    * ASTVariableInitializer
      * Is superseded by ASTExpression, through making ASTArrayInitializer implement ASTExpression.
        This is only logical, they're expressions according to JLS. See deprecation note.
    * ASTRSIGNEDSHIFT, ASTRUNSIGNEDSHIFT
    * ASTAllocationExpression
      * The concrete node is replaced by ASTConstructorCall and ASTArrayAllocation, though we could make it an interface instead of removing it

<table border="1"><tr><td>

* {% jdoc jast::ASTExpression %} and {% jdoc jast::ASTPrimaryExpression %} have
been turned into interfaces. These added no information to the AST and increased
its depth unnecessarily. All expressions implement the first interface. Both of
those nodes can no more be found in ASTs.

* **Migrating**:
  * Basically, `Expression/X` or `Expression/PrimaryExpression/X`, just becomes `X`
  * In XPath rules, the axis step `*[@Expression=true()]` matches any expression, though
  neither `/Expression/` nor `/PrimaryExpression/` can match anything now.

* {% jdoc jast::ASTLiteral %} has been turned into an interface. The fact that {% jdoc jast::ASTNullLiteral %}
and {% jdoc jast::ASTBooleanLiteral %} were nested within it but other literals types were all directly represented
by it was inconsistent, and ultimately that level of nesting was unnecessary.
  * {% jdoc jast::ASTNumericLiteral %}, {% jdoc jast::ASTCharLiteral %}, {% jdoc jast::ASTStringLiteral %},
  and {% jdoc jast::ASTClassLiteral %} are new nodes that implement that interface.
  * ASTLiteral implements {% jdoc jast::ASTPrimaryExpression %}

* **Migrating**:
  * Remove all `/Literal/` segments from your XPath expressions
  * If you tested several types of literals, you can e.g. do it like `/*[self::StringLiteral or self::CharLiteral]/`
  * As is usual, use the designer to explore the new AST structure

* {% jdoc_old jast::ASTPrimaryPrefix %} and {% jdoc_old jast::ASTPrimarySuffix %} are not nodes anymore.
Subtrees for primary expressions appear to be left-recursive now. For example,

```java
new Foo().bar.foo(1)
```
used to be parsed as
```
Expression
+ PrimaryExpression
  + PrimaryPrefix
    + AllocationExpression
      + ClassOrInterfaceType[@Image="Foo"]
  + PrimarySuffix
    + Arguments
  + PrimarySuffix
    + Name[@Image="foo.bar"]
  + PrimarySuffix
    + Arguments
      + ArgumentsList
        + Expression
          + PrimaryExpression
            + Literal[@ValueAsInt=1]
```
It's now parsed as
```
MethodCall[@MethodName="foo"]
+ FieldAccess[@FieldName="bar"]
  + ConstructorCall
    + ClassOrInterfaceType[@TypeImage="Foo"]
    + ArgumentsList
+ ArgumentsList
  + NumericLiteral[@ValueAsInt=1]
```
Instead of being flat, the subexpressions are now nested within one another.
The nesting follows the naturally recursive structure of expressions:

```java
new Foo().bar.foo(1)
---------            ConstructorCall
-------------        FieldAccess
-------------------- MethodCall
```
This makes the AST more regular and easier to navigate. Each node contains 
the other nodes that are relevant to it (e.g. arguments) instead of them 
being spread out over several siblings. The API of all nodes has been 
enriched with high-level accessors to query the AST in a semantic way,
without bothering with the placement details.

The amount of changes in the grammar that this change entails is enormous, 
but hopefully firing up the designer to inspect the new structure should 
give you the information you need quickly.

TODO write a summary of changes in the javadoc of the package, will be more
accessible.

Note: this doesn't affect binary expressions like {% jdoc jast::ASTAdditiveExpression %}.
E.g. `a+b+c` is not parsed as
```
AdditiveExpression
+ AdditiveExpression
  + (a)
  + (b)
+ (c)  
``` 
It's still
```
AdditiveExpression
+ (a)
+ (b)
+ (c)  
``` 
which is easier to navigate, especially from XPath.

</td></tr></table>



### Type grammar changes

Changelog:
* ClassOrInterfaceTypes are now left-recursive. They use AmbiguousName too, because some segments need to be disambiguated between package or type name
* TypeArgument, WildcardBound are removed, replaced with WildcardType and IntersectionType
* Add ArrayType

* Fixes
    *   [#910 AST inconsistency between primitive and reference type arrays](https://github.com/pmd/pmd/issues/910)
    * [#1150 ClassOrInterfaceType AST improvements](https://github.com/pmd/pmd/issues/1150)

<table border="1"><tr><td>

{% jdoc_nspace :jast java::lang.java.ast %}

* {% jdoc jast::ASTType %} and {% jdoc jast::ASTReferenceType %} have been turned into
interfaces, implemented by {% jdoc jast::ASTPrimitiveType %}, {% jdoc jast::ASTClassOrInterfaceType %},
and the new node {% jdoc jast::ASTArrayType %}. This reduces the depth of the relevant
subtrees, and allows to explore them more easily and consistently.

* {% jdoc jast::ASTClassOrInterfaceType %} appears to be left recursive now.
TODO document that when we're done discussing the semantic rewrite phase.

* **Migrating**:
  * There is currently no way to match abstract types with XPath, so `Type`
  and `ReferenceType` name tests won't match anything anymore.
  * `Type/ReferenceType/ClassOrInterfaceType` -> `ClassOrInterfaceType`
  * `Type/PrimitiveType` -> `PrimitiveType`.
  * `Type/ReferenceType[@ArrayDepth>1]/ClassOrInterfaceType` -> `ArrayType/ClassOrInterfaceType`.
  * `Type/ReferenceType/PrimitiveType` -> `ArrayType/PrimitiveType`.
  * Note that in most cases you should check the type of a variable with e.g.
  `VariableDeclaratorId[pmd-java:typeIs("java.lang.String[]")]` because it
  considers the additional dimensions on declarations like `String foo[];`.
  The Java equivalent is `TypeHelper.isA(id, String[].class);`

</td></tr></table>


### Annotation grammar

* Turn Annotation into an interface
* Remove Name nodes, useless in all cases
* Remove MemberValuePairs. MemberValuePair may only occur in NormalAnnotation so that node added no information.
* TBH we could also merge NormalAnnotation, MarkerAnnotation and SingleMemberAnnotation
into a single node. It's not very useful to separate them that way. We could have
a single node "Annotation", with the following grammar:
```
    Annotation        := "@" <Name #void> [ AnnotationMembers ]
    AnnotationMembers := "(" (Expression | (MemberValuePair)*) ")"
```
So eg
```
    @Foo              ~> Annotation
    @Foo()            ~> Annotation { AnnotationMembers }
    @Foo("foo")       ~> Annotation { AnnotationMembers { StringLiteral } }
    @Foo(value="foo") ~> Annotation { AnnotationMembers { MemberValuePair { StringLiteral } } }
```

Wdyt?

### Misc

* ExplicitConstructorInvocation uses ArgumentList
* EnumConstant:
    * Add a VariableDeclaratorId inside, to make it consistent with eg FieldDeclaration
    * Use the new node AnonymousClassDeclaration


## TODO

### From grammar changes
*   from next_major_development.md
    *   [ ] document example of how method calls are parsed now. How the AST looks like. E.g. `new Foo().bar.foo(1)` is now parsed as `MethodCall[foo]/FieldAccess[bar]/ConstructorCall[Foo]`.
    *    document left recursiveness when we're done discussing the semantic rewrite phase
    *    write a summary of changes in the javadoc of the package, will be more accessible.
    *   [ ] Add additional example with expressions: `1 + 2 / 3` is parsed as `1 + (2 / 3)` resulting in the following AST:

```
    AdditiveExpression[@Operator="+"]
    + NumericLiteral["1"]
    + MultiplicativeExpression[@Operator="/"]
      + NumericLiteral["2"]
      + NumericLiteral["3"]
```

*   from Java.jjt
    *    VariableDeclaratorId should use ArrayTypeDims
    *    FormalParameter in MethodDeclarator should use ArrayTypeDims
    *    NameList: TODO - rename to ThrowsClause
    *    PrimaryPrefix: some lookaheads can be simplified if we're ok with loosing some strictness
    *    PrimaryPrefix: todo we can probably simplify the lambda lookaheads
    *    Arguments: Remove the entire production+node, it's for now kept for JJTree to generate a visit method
*   Array related
    *    ASTArrayTypeDims
        *   TODO At the end {@linkplain ASTMethodDeclarator method declarator}
        *   TODO After a {@link ASTVariableDeclaratorId variable declarator id}
    * Documentation on `next_major_development.md`.
    * Sort out `ASTArrayDimsAndInits` and `ASTArrayTypeDim` -> moved into `ASTArrayAllocation`/`ASTArrayAllocationDims`
        * Seems to be part of Expression updates
    * Use ArrayTypeDims in VariableDeclaratorId
*   ASTClassOrInterfaceType:
    *    getLhsType: TODO for now, all lhs are classified as ambiguous because they may be a package name. This must be taken care of by a disambiguation phase that takes the symbol table into account.
*   ASTLambdaExpression
    *    Methods getType()... TODO these are copied from AbstractJavaTypeNode because it's easier to extend abstractMethodLikeNode
*   ASTMethodDeclarator
    *    remove the entire node. The info should be added directly to ASTMethodDeclaration
*   ASTNumericLiteral
    *   TODO all of this can be done in jjtCloseNodeScope
*   ASTResultType
    *   TODO maybe make it implement {@link ASTType}.
*   ASTSwitchExpression
    *   TODO Do we group the statements of a SwitchNormalBlock ? Do we unify their interface ? SwitchStatement implements Iterator&lt;SwitchLabel&gt; which seems shitty tbh.
*   ASTThrowStatement
    *   TODO: improve/replace method getFirstClassOrInterfaceTypeImage() -> naming or symbol table
*   ASTType
    *   TODO: implement {@link Annotatable}. Ideally, any type annotations would be children of this node, not of the parent node.
*   ASTWildcardType
    *   TODO: getTypeImage()
*   ClassScope
    *   TODO : this could actually be a primitive array... - in createBuiltInMethodDeclaration()
*   TypeHelper
    *   FIXME checking against the image is for the most part meaningless.
* Verify AST nodes comply to our "standard"
    *   Javadoc with grammar
    *   constructor package private
    *   setters package private
*   Synchronize `AbstractJavaRule` and `JavaParserVisitorAdapter` to have the same visit methods.

### misc stuff
*   https://github.com/pmd/pmd/labels/in%3Aast
*   [#1019 Breaking Java Grammar changes for PMD 7.0.0](https://github.com/pmd/pmd/issues/1019)
*   Switch statement: group statements with the label they apply to
*   BlockStatement + Statement -> interfaces
    *   BlockStatement has an odd hack for class definitions inside methods
*   Create a ThrowsList node instead of that horrible NameList for methods & constructors
    * Children should be ClassOrInterfaceType, not Name
*   Remove the Name node in imports and package declaration. In fact remove it from everywhere.
*   Does ExtendsList need that 'extendsMoreThanOne' thing?
    * Definitely not
*   Use ArrayTypeDim in the contexts it can appear:
    * After a VariableDeclaratorId
    * After the FormalParameters of a node
    * In array types (done)
*   Avoid reliance on the image of nodes. It's not semantic, some getter with a specific name should be used instead. I'd be for deprecating get/setImage from 7.0.0 on, not necessarily removing it.

*   Modifiers: Use different kinds - ClassModifiers, MethodModifiers, InterfaceMemberModifiers, ... to avoid problems like in [#1849 Preserve local class modifiers](https://github.com/pmd/pmd/pull/1849).

-   [ ] `AstImplUtil.suppresses()`: rule -> category -> tags, use tag information to know, which rules to suppress with "unused", etc.
-   [ ] `AbstractJavaNode`: beginLine, beginColumn, endLine, endColumn - setting from firstToken/lastToken? Or in AbstractNode? Since we store the first/last token, we could return the position from the tokens instead of maintaining fields beginColumn...
-   [ ] Sorting out receiver parameters: https://docs.oracle.com/javase/specs/jls/se12/html/jls-8.html#jls-8.4 - in our grammar, we have packed it into VariableDeclaratorId, so it is allowed in more places. 

-   [ ] Naming of AST Nodes: **Should all expression nodes end with the suffix Expr?** For example: `ArrayCreationExpr` instead of just ArrayAllocation. Other possible suffixes e.g. Type, Name, Literal.

### Annotation placement

* Moving the annotations inside the node they apply to is easy implementation-wise, and would be cool abstraction-wise (e.g. Annotations on EnumConstants are in EnumBody at the moment)
* We could remove those wrapper nodes that only serve to group the annotations with their subject:
 * ClassOrInterfaceBodyDeclaration, BlockStatement, TypeDeclaration, AnnotationTypeBodyDeclaration
 * Those were meant to be interfaces anyway, which are kind of emulated by eg ASTAnyTypeDeclaration and ASTAnyTypeBodyDeclaration, but we should probably remove those...
*   [ ] Use TypeAnnotationList or AnnotationList, where it is correct.
    > Basically AnnotationList should be used on all "declaration contexts" listed here:
    >
    > https://docs.oracle.com/javase/specs/jls/se9/html/jls-9.html#jls-9.6.4.1
    >
    > And TypeAnnotationList in the "type contexts" listed here:
    >
    > https://docs.oracle.com/javase/specs/jls/se9/html/jls-4.html#jls-4.11
    >
    > There is syntactic ambiguity about it, which is clarified in
    >
    > https://docs.oracle.com/javase/specs/jls/se9/html/jls-9.html#jls-9.7.4
    >
    > The BNF excerpts in the JLS don't mention explicitly whether an annotation is a 
    > type annotation or not, so we have to cross-check with those reference sections 
    > to find out which one is appropriate.
    >
    > (Not all occurrences of ( Annotation() )* have been replaced yet in our grammar.)

### General improvements needed from core

-   [ ] [#1787 Match abstract types in XPath queries](https://github.com/pmd/pmd/issues/1787)

### Open questions/ stuff for triage

*   Comments
  * Should they be part of AST?
  * Should they be accessible with the `comment()` kind test in XPath?
*   See [#1019 Breaking Java Grammar changes for PMD 7.0.0](https://github.com/pmd/pmd/issues/1019)
*   AST simpler -> towards Universal AST?
*   ClassOrInterfaceBodyDeclaration has a monstrous lookahead to check for enums
