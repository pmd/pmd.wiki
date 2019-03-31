# Java AST Changes

## Implementation plan

Goals:
* keep the 7.0.x branch buildable
* identify bottlenecks and remove them to allow as much work to be done in parallel 
* 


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
                                          +--------+                                               +------------------+
                                          | Parser |                                               | New symbol table |
                                          +--------+                                               +------------------+


                                   +                   Temp                                 Symbol interfaces
                                   |                processing                                       +
                                   |                  stages                                         |
Expressions + type grammar +------>+                    +                                            |
                                   |                    |                                 +-----+----------+------+
   +---------------------------+   +------------------+ |                                 |     |    |     |      |
   |Misc AST changes           |   |                  | |                                 v     v    v     v      v
   |                           |   |                  v v                                 +-----+----+-----+------+
   |                       +------>+                   Temp                                 Symbol implementations
   |                           |   |                 disambig +---------+                            +
   |                           |   |                   pass             |                            |
   |   Annotation changes? +------>+                    +               |                            |
   |                           |   |                    |               |                            |
   |                       +------>+                    v               |             Local          |
   |                           |   |                  Typeres           |         symbol tables  +-->+
   |                           |   |                  update            |                            +-------------> Reflective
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





## Expression grammar

**Download and run [this fat jar](pmd-ui-fat-7.0.0-SNAPSHOT.jar) to check out the current version**

Changelog:
  * Make ASTVariableInitializer, ASTExpression, ASTPrimaryExpression, ASTLiteral interfaces
  * Implement #1661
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