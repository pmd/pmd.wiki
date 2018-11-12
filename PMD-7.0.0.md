This page collects features considered for the next major release PMD 7.0.0.

Development happens on branch [pmd/7.0.x](https://github.com/pmd/pmd/tree/pmd/7.0.x).

Milestone: https://github.com/pmd/pmd/milestone/19

Details to be filled...



# Java8
* Switch to Java 8 as minimum runtime. Code upgrade to use Java 8…

# Grammar changes
* See https://github.com/pmd/pmd/issues/1019
* Java Grammar changes (align more closely to JLS)
  * Making AST simpler, remove unnecessary nodes
  * e.g. A = (B | C | D)
  * A could be a interface, which B,C,D implement
  * A is #void -> AST is not so deep
  * Nodes A = B
  * Literal - split it up into StringLiteral, IntegerLiteral, … several subtypes
  * AST simpler -> towards Universal AST

> The grammar has some odd bits:
> *    BlockStatement has an odd hack for class definitions inside methods
> *    enumLookahead() seems like a bit of overkill, can it use Modifiers somehow?
> *    The whole "discardable node" thing seems wasteful
> *    Does ExtendsList need that 'extendsMoreThanOne' thing?
> *    ClassOrInterfaceBodyDeclaration has a monstrous lookahead to check for enums
> *    ClassOrInterfaceType gloms together dotted names... is that the right thing to do? -> #1150 #1367
> *    Some complicated annotations are currently broken

(from https://github.com/pmd/pmd/wiki/Roadmap-and-future-directions#code-cleanups)

* Should we stop supporting Java < 1.5? This would allow us to simplify the parser, the main advantage being that "assert" and "enum" would be tokens (for now they're &lt;IDENTIFIER>, and we're forced to do a lookahead at each use site). But it would also remove jdk version checks for some annotations, generics, varargs, foreach loop, etc. Public support for 1.5 ended in 2009, paid customer support ended in 2015.

# New schema
* Goal: better schema validation, e.g. clearly know which attributes are mandatory/optional. Currently 2 use cases are mixed: rule definition, rule reference. Also xpath rules could use some syntactic sugar (currently they are just normal rule definition).

See [[Discussion: new schema|Schema-version-7.0.0]]

# Property framework

See [[Discussion: property framework|Property-framework-7-0-0]]


# Logo

# Logging
* Use slf4j api for logging instead of java.util.logging directly
* https://github.com/pmd/pmd/issues/896

# Public API
* Breaking API changes: https://github.com/pmd/pmd/issues/881
* Clearly define private/public API: https://github.com/pmd/pmd/issues/995


# Remove Jaxen
* rulechain: Transforming XPath expressions to use the rulechain with Saxon
    * [#1243](https://github.com/pmd/pmd/issues/1243)
    * [#1244](https://github.com/pmd/pmd/issues/1244)
* boolean comparison @Private=’true’... -> drop compatibility? autofix?

# CLI
* I'd like to see more GNU-style command line options, e.g. `--long-options` an `-l` (short ones).

# GUI and other tooling
* Maybe rewrite CPD GUI in JavaFX?
* RuleSet Editor?
* RuleSet Migration Tool

# Documentation
* Better documentation of internals
  * Usage of [plantuml](http://en.plantuml.com/), e.g. via https://github.com/yegor256/jekyll-plantuml
* See also https://github.com/pmd/pmd/wiki/Roadmap-and-future-directions#better-documentation


