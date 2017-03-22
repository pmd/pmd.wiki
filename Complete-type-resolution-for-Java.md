# Complete type resolution for java
#### Proposal by [Bendegúz Nagy](https://github.com/WinterGrascph/) for implementing complete type resolution for Java, based on [this project idea](https://github.com/pmd/pmd/wiki/Project-Ideas-%5BMature%5D#complete-type-resolution-for-java).
## Issues
* Incomplete type resolution: Type resolution is implemented by an AST visitor named [ClassTypeResolver](https://github.com/pmd/pmd/blob/master/pmd-java/src/main/java/net/sourceforge/pmd/lang/java/typeresolution/ClassTypeResolver.java). The visitor traverses the whole AST and assigns each node it's type. Currently, what's missing is handling ASTPrimaryExpression, ASTPrimaryPrefix and ASTPrimarySuffix correctly.

* Inefficiency: When a rule requests type resolution, the whole AST tree is parsed even though rules mostly care for only a small portion of the tree.

## Goals

* Complete the implementation of the type resolver so that each AST node which has a type, can know it's type.
* Produce at least one rule demonstrating that complete type resolution is supported
* Analyse the performance of on-demand type resolution, improve upon complete AST tree processing if required
* Expose all the feature of type resolution to XPath based rules
* Merge back the rules requiring type resolution into the standard rule set

## Impact
* Providing complete type resolution makes way for creating much more complex and useful rules which would not be achievable without it.

## Proposed mentors
* [Juan Martin Sotuyo Dodero](https://github.com/jsotuyod)
* [Andreas Dangel](https://github.com/adangel)

# Proposed approach

Code examples can be found here at [this repository](https://github.com/WinterGrascph/PMD-complete-type-resolution). 

Note: pmd only has to deal with semantically correct code, thus in many cases shortcuts can be taken with this assumption because the task at hand doesn't require to identify uncompilable ambiguity. For example the search can end after finding the first simple name matching a field.

Most expressions fall into being PrimaryExpressions with PrimaryPrefix and one or more PrimarySuffix child nodes. These include: literals, ClassLiterals, this keyword, TypeName.this keyword, expressions in parentheses, class instance creation, field access, array access, method invocation and method references.

Literals, ClassLiterals and expressions in parentheses are already handled by the current implementation.

#### Field access
Field access is relatively simple compared to method invocations for example. First we have to identify that we are dealing with field access, "field = 10" would produce AST nodes Primary[Prefix["field"]]. Switching on the string in the prefix node, excluding keywords like "this" and "super" should do the trick. Other cases like (...).field are yet again easily distinguishable from other PrimaryExpressions.
After that, resolution can take two paths depending on if we are dealing with a simple name or not. With simple names the first local variable, parameter or visible field has to searched for.
Not simple name cases consist of Primary.field, super.field, TypeName.super.field, TypeName.field.  
* In case of Primary.field: the type of Primary has to be searched for 'field'.  
* In case of super.field: the innermost (think Nested classes) where this expression occurs has to be searched for 'field'.  
* In case of TypeName.super.field: the first lexically enclosing type declaration's T type has to be searched fro 'field'.  
* In case of TypeName.field, let TypeName be T: if T is a class or interface find static variable, if T is an expression the T is it's declared type and search that.

Care: fields may shadow type declarations. -> with qualified names (Q.field) Q has to be determined to be an expression or a type first.  
Care: I've no idea what capture conversion is.  
Note: this.field is not special, 'this' delegates to determining a primary expression's type.  
Note: super.field could just as well be 'not special'.  

[Fields](https://docs.oracle.com/javase/specs/jls/se8/html/jls-15.html#jls-FieldAccess) | 
[Simple names](https://docs.oracle.com/javase/specs/jls/se8/html/jls-6.html#jls-6.5.6.1) | 
[Qualified names](https://docs.oracle.com/javase/specs/jls/se8/html/jls-6.html#jls-6.5.6.2) | 
[Primary.field](https://docs.oracle.com/javase/specs/jls/se8/html/jls-15.html#jls-15.11.1) | 
[super.field](https://docs.oracle.com/javase/specs/jls/se8/html/jls-15.html#15.11.2) | 
[Capture conversion](https://docs.oracle.com/javase/specs/jls/se8/html/jls-5.html#jls-5.1.10) |  
[Some code examples](https://github.com/WinterGrascph/PMD-complete-type-resolution/blob/master/src/main/java/com/bende/examples/FieldAccess.java)  

#### Method invocation





