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
* [Juan Martin Sotuyo Doderof](https://github.com/jsotuyod)
* [Andreas Dangel](https://github.com/adangel)

# Proposed approach

#### Finish PrimaryExpression, PrimaryPrefix and PrimarySuffix

Code examples can be found here at [this repository](https://github.com/WinterGrascph/PMD-complete-type-resolution). 