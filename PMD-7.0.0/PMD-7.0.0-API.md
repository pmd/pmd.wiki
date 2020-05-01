Main Issue: [[core] Define clearly private and public API #995](https://github.com/pmd/pmd/issues/995)

# Status

*   unclear

# What's left to do

*   unclear
*   First step: clarify general principles (not null, logging, exceptions, assertions, internal vs. impl, ...)
*   Second step: break this up into smaller pieces, that means, define separate API parts. Define package names, modules.

# Topics

## General principles

### Nullable

### Package Names

### Compatibility

### Glossary


## CLI API

*   Issues
    *   [ ] [[core] Consolidate PMD CLI into a single command #2234](https://github.com/pmd/pmd/issues/2234)
    *   [ ] [[core] Allow CLI to take globs as parameters #1445](https://github.com/pmd/pmd/issues/1445)
    *   [ ] [[core] Allow to set additional java runtime options on CLI #898](https://github.com/pmd/pmd/issues/898)
    *   [ ] [[core]CPD: supporting regular expression for "--exclude" option #1763](https://github.com/pmd/pmd/issues/1763)


## Programmatic API to call PMD

*   Loading files -> file extensions, data sources
*   Processing API
    *   progress report
*   Multifiles Analysis

*   Issues
    *   [x] [[core] Remove filters #2198](https://github.com/pmd/pmd/pull/2198)
    *   [ ] [[core] Fixes 1536: language file filter not applied when a command line spec contains … #120](https://github.com/pmd/pmd/pull/120)
    *   [ ] [[core] Refrain from using File / filename internally in favor of DataSource #2004](https://github.com/pmd/pmd/issues/2004)
    *   [ ] [[xml] Please externalize the mapping of file extensions to languages as preference file #461](https://github.com/pmd/pmd/issues/461)


## RuleSet API

*   [[New Schema|Schema-version-7.0.0]]

*   Issues
    *   [ ] [[core] Deprecate <lang>-<ruleset> hyphen notation for ruleset references #2352](https://github.com/pmd/pmd/issues/2352)
    *   [ ] [[java] Add references to CWE issues on applicable rules #1765](https://github.com/pmd/pmd/issues/1765) - because that affects rule set API
    *   [ ] [[core] questions for getting all ruleset #1335](https://github.com/pmd/pmd/issues/1335)


## Rule API

*   [[Property framework|Property-framework-7-0-0]]
*   Reporting Violations
*   i18n for (rule) violation messages
*   Violation Suppressing
*   Rules based on AST, Text, scripting language (groovy, future)
    *   Rule != visitor, separating rules and visitors
*   Logging of processing errors (cross-cutting!)
*   Rule Execution Lifecycle (start, end, ...)
*   Rule Development Lifecycle (incubating, stable, deprecated)
*   Rule Chain

*   Issues
    *   [x] [[core] Violation suppressors #2055](https://github.com/pmd/pmd/pull/2055)
    *   [x] [[core] Remove statistical rule (final step) #2005](https://github.com/pmd/pmd/pull/2005)
    *   [ ] [[core] Discussion & implementation plan for property framework changes #1432](https://github.com/pmd/pmd/issues/1432)
    *   [ ] [[core] Apply the new PropertyDescriptor<Pattern> type where applicable #1027](https://github.com/pmd/pmd/issues/1027)
    *   [ ] [[core] Report unused violation suppression comments/annotations #2074](https://github.com/pmd/pmd/issues/2074) - because we need to support it in the APIs
    *   [ ] [[core] Update remaining properties to use PropertyFactory #2450](https://github.com/pmd/pmd/pull/2450)
    *   [ ] [[core] Allow abstract node types to be valid rulechain visits #1785](https://github.com/pmd/pmd/issues/1785)
    *   [ ] [[core] Allow numeric properties to be within an unbounded range #1204](https://github.com/pmd/pmd/issues/1204)


## Reporting API

*   Renderers
*   Logging of processing errors (cross-cutting!)

*   Issues
    *   [ ] [[core] Simplify Report API #1962](https://github.com/pmd/pmd/issues/1962)
    *   [ ] [[core] Render config errors #194](https://github.com/pmd/pmd/issues/194)
    *   [ ] [[core] PMD must display number of rules contravened or errors found #1995](https://github.com/pmd/pmd/issues/1995)


## Language Implementing API

*   AST, Node, NodeStream, DataMap, @Text (textual representation of a node)
    *   Designer Bindings / Tree Dumper
    *   Autofix/Quickfix -> Document API
*   Parser + Parser Options
*   Metrics
*   Language Module
*   CPD vs. PMD
*   Symbol Table
*   Dataflow
*   Mixing Languages
*   Logging of processing errors (cross-cutting!)
    *   Semantic Error vs. Parsing Error
*   Grammar
    *   javacc
    *   antlr
    *   decorater / treebuilder

*   Issues
    *   [x] [[core] Add wildcards to node stream API #2405](https://github.com/pmd/pmd/pull/2405)
    *   [x] [[core] Generify GenericToken, cleanup Token managers & CPD #2371](https://github.com/pmd/pmd/pull/2371)
    *   [x] [[core] Simplify metrics framework (for PMD 7) #2292](https://github.com/pmd/pmd/pull/2292)
    *   [x] [[core] Cleanup language version handlers #2248](https://github.com/pmd/pmd/pull/2248)
    *   [x] [[core] Merge JavaCC build scripts #2211](https://github.com/pmd/pmd/pull/2211)
    *   [x] [[core] Things missing in the node stream API #2220](https://github.com/pmd/pmd/pull/2220)
    *   [x] [[core] NodeStream API #1622](https://github.com/pmd/pmd/pull/1622)
    *   [x] [[core] Wire processing stages into SourceCodeProcessor #1796](https://github.com/pmd/pmd/pull/1796)
    *   [x] [[core] Antlr visitor rules #1774](https://github.com/pmd/pmd/pull/1774)
    *   [x] [[core] Abstract away optional AST traversals (first step) #1426](https://github.com/pmd/pmd/pull/1426)
    *   [ ] [[RFC] [POC] - report missing classes #1371](https://github.com/pmd/pmd/pull/1371)
    *   [ ] [[core] Language version comparison #1603](https://github.com/pmd/pmd/issues/1603)
    *   [ ] [[core] `isFindBoundary` should not be an attribute #2218](https://github.com/pmd/pmd/issues/2218)
    *   [ ] [[core] Support configurable tabsize for AST node position in reports #292](https://github.com/pmd/pmd/issues/292)
    *   [ ] [[core] RFC: Analyzing embedded snippets from other languages #237](https://github.com/pmd/pmd/issues/237)
    *   [ ] [[core] DFA hits a hard limit of 6 iterations without results and logs #873](https://github.com/pmd/pmd/issues/873)
    *   [ ] [[cpd][core] Add displaying total number of tokens per file #1569](https://github.com/pmd/pmd/issues/1569)
    *   [ ] [[core] Conflicting contracts of getChild between PMD & Antlr #2235](https://github.com/pmd/pmd/issues/2235)

## XPath

*   XML schema of AST
*   @NoAttribute extension
*   Logging of processing errors (cross-cutting!)

*   Issues
    *   [x] [[core] Support NoAttribute for XPath #1825](https://github.com/pmd/pmd/pull/1825)
    *   [x] [[core] Remove default implementation of getXPathNodeName #1826](https://github.com/pmd/pmd/pull/1826)



## Debugging Support

*   Designer Bindings
*   Tree Dumper
*   toString of Nodes...
*   Testframework
*   Benchmark

*   Issues
    *   [x] [[core] Remove dummy language modules #2035](https://github.com/pmd/pmd/pull/2035)
    *   [x] [[core] Remove dump facade #1801](https://github.com/pmd/pmd/pull/1801)
    *   [ ] [[test] Rule tests don't handle Rule configuration errors #1473](https://github.com/pmd/pmd/issues/1473)


## Miscellaneous

Stuff the doesn't fit into the categories above.

*   Source Code Minimizer (-> https://github.com/pmd/pmd-scm). Different use case.



# Related issues

*   Unsorted list of related issues:
    *   [x] [[core] Add checker-qual dependency #1827](https://github.com/pmd/pmd/pull/1827)
    *   [ ] [[all] Breaking API changes for 7.0.0 #881](https://github.com/pmd/pmd/issues/881)
    *   [ ] [[core] Autofixes feature development #693](https://github.com/pmd/pmd/issues/693)
    *   [ ] [[core] Adopt JApiCmp to enforce control over API changes #494](https://github.com/pmd/pmd/issues/494)
    *   [ ] [[pom] Maven POM Rules don't check files named "pom.xml" #1540](https://github.com/pmd/pmd/issues/1540)

-----

# First details

*   API "types"
    *   Language modules ("adding a new language")
        * Make it easy to implement a new language
        * Remove duplication!
        * Metrics framework:
            * cache metric in the node, not in that global cache
              * eases garbage collection, removes static state,
              plays well with multifile (only data available is
              in the nodes).
        * Dataflow api
        * Custom Violation Suppressors (see [#2055](https://github.com/pmd/pmd/pull/2055))
        * Designer Bindings (see [#2118](https://github.com/pmd/pmd/pull/2118))
    *   Rule ("adding custom rule")
        *   Test framework (pmd-test, pmd-lang-test)
            *   Kotlin DSL for node/AST tests
            *   Rule tests
        *   Properties framework
            *   See [[Discussion: property framework|Property-framework-7-0-0]]
            *   allow to use properties in rule messages, e.g. `$0 exceeds the configured minimumLength of $minimumLength`...
        *   XPath, see [[XPath for 7.0.0|PMD-7.0.0-XPath]]
        *   Reporting violations
    *   Ruleset management (loading, schema, …)
        *   Goals:
          * better schema validation, e.g. clearly know which attributes are mandatory/optional. Currently 2 use cases are mixed: rule definition, rule reference.
          * Also xpath rules could use some syntactic sugar (currently they are just normal rule definition).
          * Less noisy warning/ error handling (eg hide multiple warnings behind a "your ruleset has warnings"), e.g. avoid issues like [#1794 [core] Ruleset Compatibility fails with excluding rules](https://github.com/pmd/pmd/issues/1794)
          * See also [sf issue 1537 [core] Implement strict ruleset parsing](https://sourceforge.net/p/pmd/bugs/1537/)
          * Maybe allow for multiple instances of the same rule in a ruleset. USe case could be:
            *   Rule A with property X=Y and priority 1 (e.g. EmptyCatchBlock with allowCommentedBlocks=true)
            *   Rule A with property X=Z and priority 3 (e.g. EmptyCatchBlock with allowCommentedBlocks=false)
            *   In that case, both rules should be executed, but the reported violations have a different priority.
                This allows for failing the build for "serious" problems and have a report with all problems at
                the same time. One issue with that is of course, that the two rules overlap, so that for
                catch blocks with comments, two violations will be reported. We might consolidate that and
                just retain the violation with the highest priority.
            *   See [comment #2006#issuecomment-547212238](https://github.com/pmd/pmd/issues/2006#issuecomment-547212238).
        *   Better output of what's going on: e.g. active rules, ignored rules due to minimum priority, ...
            *   See [comment at #2006#issuecomment-540242439](https://github.com/pmd/pmd/issues/2006#issuecomment-540242439)
            *   Currently this is logged only in debug
        *   Schema update: [[Schema Version for 7.0.0|Schema-version-7.0.0]]
        *   Tooling:
            *   Have a tool, that analysis your ruleset and tells you: Which rules are available but not used by your ruleset?
                Which rules are used by your ruleset, but a deprecated? That would be a interesting info when
                upgrading from one PMD version to the next.
            *   Maybe part of a ruleset editor?
            *   See [comment at #2059#issuecomment-547274683](https://github.com/pmd/pmd/pull/2059#issuecomment-547274683)
    *   Logging/ error handling
        *   Error handling: We should avoid flooding users with deprecation warnings.
    *   Programmatic API
        *   users: CLI, maven, eclipse-plugin, ant task (gradle)
        *   think from "how" the API must be used (what would a "perfect" API look like),
            *   then work out what needs to change
        *   report, formatters
            *   properties… on the command line
            *   deprecate properties? renderer properties should be private, implementation detail.
            *   Proper handling of charset/encoding
            *   [#1962 [core] Simplify Report API](https://github.com/pmd/pmd/issues/1962)
        *   CLI
            *   I'd like to see more GNU-style command line options, e.g. `--long-options` an `-l` (short ones).
            *   [#1445 Allow CLI to take globs as parameters](https://github.com/pmd/pmd/issues/1445)
            *   Add `--version` option to display the version and capabilities (supported languages). See also discussion on [#1913 [core] "-help" CLI option ends with status code != 0](https://github.com/pmd/pmd/issues/1913).
        *   [#461 Please externalize the mapping of file extensions to languages as preference file](https://github.com/pmd/pmd/issues/461)
            *   [#1540 Maven POM Rules don't check files named "pom.xml"](https://github.com/pmd/pmd/issues/1540)
        *   Core AST API - see below [Language Specific Improvements](#language-specific-improvements)
        *   "Document Manipulation API" - `net.sourceforge.pmd.document`. API added when working on quick fixes/autofixes.
*   API Tooling
    *   We should really consider JApiCmp or similar, see [#494 [core] Adopt JApiCmp to enforce control over API changes](https://github.com/pmd/pmd/issues/494)
*   Existing issues (to be integrated into this wiki)
    *   [#881 Breaking API changes for 7.0.0](https://github.com/pmd/pmd/issues/881)
    *   [#995 Define clearly private and public API ](https://github.com/pmd/pmd/issues/995)

*   Type of rules
    *   Parsed
        *   Java implementation
        *   XPath
        *   Groovy script (future)
    *   Tokens?
    *   File based (no parsing, plain text - e.g. regex)

## Language Specific Improvements
This includes changes to the AST.

*   All Languages
    *   setters for the AST nodes should be package private. These are called only during parsing.
    *   deprecate `Node.getImage()` - it is too generic. In each node, it has a different meaning (e.g. variable name, method name, ...).
    *   More useful AST navigation: e.g. a if statement has a condition, so there should be a `getCondition()` which returns the correct child.
    *   Support for ANTLR based grammars with Swift as an example language
        *   see project [Full Antlr Support](https://github.com/pmd/pmd/wiki/Taken-Ideas-Archive#full-antlr-support)
        * [x]   [#1658 [core] Node support for Antlr-based languages](https://github.com/pmd/pmd/pull/1658)
        * [x]   [#1698 [core] [swift] Antlr Base Parser adapter and Swift Implementation](https://github.com/pmd/pmd/pull/1698)
        * [x]   [#1774 [core] Antlr visitor rules](https://github.com/pmd/pmd/pull/1774)
        * [ ]   Create a sample rule for swift
        * [ ]   XPath support for Antlr based grammars
        * [ ]   Unit tests for Antlr support
        * [ ]   Documentation
    *   Support for language agnostic suppression mechanism (like `@SuppressWarning('abc')`). This applies
        at least for Java and Apex.
        * See [#1927 [java] Refactor annotation suppression](https://github.com/pmd/pmd/pull/1927) (`AnnotationSuppressionUtil`)
        * Could use rule tags/category information?
        * See also [#1900 [java] Full @SuppressWarnings support](https://github.com/pmd/pmd/issues/1900)



## Internal implementation of source processing

Is this maybe part of language module api?

*   [ ] Document plan around source processing stages
    *   [x] [#1426 [core] Abstract away optional AST traversals (first step)](https://github.com/pmd/pmd/pull/1426)
    *   [ ] [#1796 [core] Wire processing stages into SourceCodeProcessor](https://github.com/pmd/pmd/pull/1796)
*   Analysis context? Might be helpful with [#1371 [RFC] [POC] - report missing classes](https://github.com/pmd/pmd/pull/1371)
*   Rule chain -> performance


-----

# API General Design Goals

*   Reduce published API as much as possible. Expose abstractions as interfaces, but don't publish the implementation.
*   PMD core should depend on a set of interfaces that language implementations can implement however they want, provided they respect the contract of the interface.
*   API is considered NonNull unless otherwise noted.
*   We use [The Checker Framework](https://checkerframework.org/) with the `@Nullable` annotation to mark
    parameters or return types nullable.

## Optional vs. `@Nullable`

(From https://github.com/pmd/pmd/pull/1759)

> One thing I decided which may be controversial is not to use `java.util.Optional` in the AST API. Instead I went with JSR
> 305's `@Nullable` and `@Nonnull` annotations, for several reasons:
>   * The Optional type was initially added as a form of documentation, specifically for return types (eg not for fields or
> method parameters). Nullable annotations achieve the same goal but may be used in all places where it's useful, without
> having to explicitly wrap and unwrap optionals everywhere.
>   * Using annotations makes it possible to incrementally migrate the codebase to this better documented form, without
> introducing API breaking changes. Many existing methods that have a nullable result won't need to be broken.
>   * Using annotations improves the Kotlin compatibility by a long range. The AST API can be deemed idiomatic in both Java
> and Kotlin.
>   * The Optional API is very incomplete anyway, eg it lacks an `isEmpty` method, `ifPresentOrElse`, or
> [`or`](https://docs.oracle.com/javase/9/docs/api/java/util/Optional.html#or-java.util.function.Supplier-)  (added in Java
> 11, 9 and 9 respectively), there's still no `ifEmpty`. Many times you just want to check whether a node is present, in
> which case dealing with Optional instead of doing a simple null check is obnoxious. When you do want to use Optional
> features like `map` or stuff then `Optional.ofNullable` is easy to add.
>   * The difference that made me switch is that it's possible to override a Nullable method with a Nonnull method, which is
> of course not possible with Optional. This allows more things to be abstracted. E.g. you can have an interface
> `QualifiableExpr { @Nullable getLhs(); }` and implement it in `ASTArrayAccess` with a `@Nonnull`, instead of having to
> return a never-empty Optional.


## Language API

* Language instances should only be retrieved queried from `LanguageRegistry`. LanguageRegistry could be simplified, eg it's very error-prone to have to rely on strings, and finding the right type of "name" for a language. (findLanguageByTerseName, findLanguage, ...)
  * I'd say we should publish an enum of standard language ids, and have a method `LanguageRegistry#findByKey`. E.g.
```java
// if java is not on the classpath, returns null.
Language java = LanguageRegistry.findByKey(StandardLanguages.JAVA);
```

* Instances of interfaces like LanguageVersionHandler, Parser and stuff should only be retrieved from the corresponding Language instance. Eg.
```java
Parser javaParser = LanguageRegistry.findByKey(StandardLanguages.JAVA).getParser();
// But NOT
JavaParser j = new JavaParser();
```
  * That decouples client code from the implementation classes, which is the whole point of publishing interfaces. The implementation classes can be made internal and changed at our discretion.
  * LanguageVersion should be turned an interface. The current ordering behaviour is broken (refs [#1603](https://github.com/pmd/pmd/issues/1603)) and language implementations should be able to implement it at their own discretion. Language versions could for example be implemented in some enums to get a consistent ordering.
  * The problem of relying on strings is also true for language versions. We could eg publish enums in language modules that represent standard language versions. E.g. in the Java module:
```java
// usage if you have a compile dependency on pmd-java
// clients of just pmd-core should still use the Language instance directly
LanguageVersion java12 = JavaVersions.JAVA_12.get();
// published Api of pmd-java
// the class or enum implementing LanguageVersion is internal
enum JavaVersion {
   // ...
   ;
   private String myName; // found out by constructor

   public LanguageVersion get() {
      LanguageRegistry.findByKey(StandardLanguages.JAVA).getVersion(myName);
   }
}
```

# Description of the new APIs

TODO

## Rulesets

* Make a nice Java API to get the category rulesets for a language / list built-in rules
* `getCategories()`: could be a enum, we have a fixed set of categories.

## AST API

*   New annotation `@NoAttribute` -> [#1825 Support NoAttribute for XPath](https://github.com/pmd/pmd/pull/1825)
*   What methods do the super classes (`AbstractNode`, ...) provide?
*   Can we come up with "rules", how a AST node should usually be implemented?
    *   When to implement Iterator?
    *   What data to expose?
    *   constructor package private
    *   Javadoc requirements (grammar relations)
    *   concrete node classes should be final
    *   any setters for fields should be package private as well (only used by the parser)
* I think some preliminary guidelines should be:
    * The API of an AST is published *for rule developers*. So the API
         * should hide what's not relevant to someone examining the AST. No construction methods, no setter, no obscure public base classes, with which a node can have 10 possible types.
         * should be high-level. `n.getLastChild()` is more intuitive than `n.jjtGetChild(n.jjtGetNumChildren() - 1)`,  `klass.getSimpleName()` is better than `klass.getImage()`.
         * should be well documented. You shouldn't have to look at the implementation to find out what a method does.
         * BNF snippets should describe all the possible states a node can have when it ends up in a rule. That's to avoid the rule developer finding out about an edge case in the wild. That's also for us to consider all edge cases when making the API, without having to spend our time in the grammar file.
             * At least I'm doing so right now: bnf snippets for abstract types enumerate the possible subtypes.
         * Nodes should expose the accessors that are relevant to them and only those. Methods like `ASTThrowStatement#getFirstClassOrInterfaceTypeImage` are way too specific, and are perhaps used by one rule in the codebase.

* More petty things:
   * [This jjtree generated comment](https://github.com/pmd/pmd/blob/master/pmd-java/src/main/java/net/sourceforge/pmd/lang/java/ast/ASTThrowStatement.java#L17-L19) should be removed everywhere. It prevents the nodes from inheriting a richer documentation.
   * Nodes should have as shallow a class hierarchy as possible. Class hierarchies like those of `AbstractJavaAccessTypeNode` or `MethodLikeNode` and co are inflexible and too specific. `LambdaExpression` has a method `isStrictFp` because of that. I don't mind about interface hierarchies with default methods, but nodes shouldn't

*  Naming: Similar nodes should have a common suffix, like "Expr", "Type", "Name", ...
*  Override `jjtGetChild()` to return the specific child type, if it can be only one
    type. No need for casting then.
    In [#1622](https://github.com/pmd/pmd/pull/1622) there's this interface [`SingleChildNode`](https://github.com/pmd/pmd/pull/1622/files#diff-5e3c8b1639c485f84873a1f972fe4291) that's meant to enforce this pattern.

*   `AbstractJavaNode` overrides `getBeginLine()`/`getBeginColumn()`, taking the
    position from the first token ... does this make sense for other languages too?
    Should we have something like `getPosition()` on the nodes? (to not have 4 methods
    to read the position... beginLine, beginColumn, endLine, endColumn). The position
    could also have convenience methods like "length", "offset".

- [x] [#1800 Unimplement org.w3c.dom.Node from the XmlNodeWrapper](https://github.com/pmd/pmd/pull/1800) - provide `getFirstChild()`, `getLastChild()` convienience methods

- [ ] The designer uses javadoc from AST nodes. So all AST nodes should provide a small BNF snippet of the grammar marked with `<pre class="grammar">...</pre>`. It might also provide docs for XPath attributes of the current AST node.

*   Uniform handling of comments and whitespaces
    *   comments should be nodes?
    *   should we keep whitespace as special nodes as well?

*   [x] Default methods on generated visitor interfaces for all languages, similar to [#1446 [java] Use default method on generated visitor interfaces](https://github.com/pmd/pmd/pull/1446)

*   Consider adding something like `T getData(DataKey<T> key)` to the node interface, where `DataKey` just ensures the visible API is strongly typed
    * In fact, the designer already has something like that: [DataHolder](https://github.com/pmd/pmd-designer/blob/master/src/main/java/net/sourceforge/pmd/util/fxdesigner/util/DataHolder.java). Nodes should most probably contain a DataHolder of the sort.
    * The current `getUserData` would map naturally to this new system.
    * This makes the AST "extensible" externally by our internal subsystems, and by external tools (eg designer)

*   Consider introducing a real "RootNode" kind of node type. In Java we have now (in PMD 7 java-grammar) both
    a `ASTCompilationUnit` and a `getRootNode()` method. Apex has multiple root nodes (see [#1937 [apex] Apex
    should only have a single RootNode](https://github.com/pmd/pmd/issues/1937). In PLSQL, I've implemented a way
    to get hold of the complete source code of the analyzed file. In that case, this root node
    might be a file node "FileNode" (however, the analyzed source code does not need to originate from files only,
    it could also be downloaded from the web or from a database).
    *   Each language should have only one node type, that serves a a root node.
    *   It might be a "virtual"/"artificial" node like "CompilationUnit". Maybe the name should be
        something like "CodeUnit", "AnalyzedCodeUnit". It is the "thing" on which PMD operates,
        the "DataSource".


*   Deprecate `getImage()`, introduce getters with speaking names, like `getVariableName()`, `getMethodName()`,
    `getLiteralAsString()`.

    Note: The Designer will need some way to "pretty print" the nodes for the tree view. Maybe we need to provide
    some kind of "NamingService", that each language can provide. The default implementation could just use
    `toString()`, but languages could return more info for specific nodes, like for VariableDeclarationId the
    variable name.

*   [x] [#2172 Deprecate Jjtree methods from the node interface](https://github.com/pmd/pmd/pull/2172)
    *   The methods "testingOnly..." must be removed.
    *   Which methods should we expose on the AST classes? Currently we have these **jjt\*** methods like
        `jjtAddChild()`, `jjtClose()`, `jjtGetParent()`, ... . While we definitely need to have methods to traverse
        the tree (getParent(), getChild(int)), they probably shouldn't be called that way. It's PMD's AST API, not
        javacc/jjtree.
        If the methods are needed by jjtree, then maybe we can make them package-private. Probably needs adjustment
        of the generator/ant script.
    *   AbstractNode is becoming completely irrelevant, each language implementation is only using a different subset
        of the fields.

        Eg. the "id" of a node is widely misunderstood in all our codebase as something that must be unique for each
        node (see the number of tests that create nodes manually with an ID of zero or one), but it's just something
        that JJTree forces on us to select the xpath name of a node. Non-jjtree implementations don't need it,
        and JJTree could just as well be passing the string directly. Meaning, that has nothing to do on the interface.

        Wrapper implementations delegate most state to the underlying node and don't make use of the fields.
        Even some JJTree ASTs delegate their text positions to their tokens (new Java grammar),
        so that these four `int` fields are redundant.

        With Java 8, we can use default methods and so AbstractNode is more and more useless.

*   [x] Cleanup work on 7.0.x: [#2447](https://github.com/pmd/pmd/pull/2447) (cleanup abstract node), [#2239](https://github.com/pmd/pmd/pull/2239) (merging javacc build scripts) 
    * Share implementations for the Jjtree builder (eg JjtreeJavaParserState)
    * Stop using JavaCC to generate stuff like ParseException/TokenMgrError, those are part of our API and we should
    properly own them.
    * Factorize all those Ant generator scripts into a single one
      * This is an enabler for all the points above. It helps us keep changes to shared Javacc logic in sync across PMD.
      Sharing logic increases test coverage.

*   [ ] [#2166](https://github.com/pmd/pmd/pull/2166) doesn't handle unicode escapes gracefully. Do something about it
    when all JavaCC languages are on the same page.

### Description of the new NodeStream API

Package: **net.sourceforge.pmd.lang.ast**

Implementation: [#1622 [core] NodeStream API](https://github.com/pmd/pmd/pull/1622)

In java rule implementations, you often need to navigate the AST to find the interesting nodes. In PMD 6, this
was often done by calling `jjtGetChild(int)` or `jjtGetParent(int)` and then checking the node type
with `instanceof`. There are also helper methods available, like `getFirstChildOfType(Class)` or
`findDescendantsOfType(Class)`. These methods might return `null` and you need to check this for every
level.

Therefore, the **NodeStream API** provides easy to use methods that follow the Java Stream API (`java.util.stream`).

![Node and Node Stream](https://www.plantuml.com/plantuml/png/nLNRRjim37tFL-ZH0O9yGU1sA3gWmveEZeizApAT2955GvAtTaF_VPJjn4uYPywkVh1byl285v6Ise79kG2sn0pOzmcZnozNpW0l5duPCswRtsWQrekjL9a1FQJFm0hG6TVEZe0ycHMeV0Z8jG3hqDYV0WuyfxYav_6TujPwYQbNqm2sx_q8UEVW6VXjCf572M-ishIt5BTBrCjAAPR6pE5GuearLzmzyZ9wNsdX9Eh53RDL2OQbCtR3uCMHqvRTUYw-LlqD5vqwYMDMy9BCGbiKLz0dWqGKI2uLnHrzCf19mHqSoFhHbdjjYA44s4Ltg6rLW0cQyzhDOARGx3wWr5qiyxdtoLWtOqSo2m9rTYASp-VCK4r3Rlc8THO5Sqjg8pVRe1t5-ck6WeijP558vVWE8ZfWL8UNbVmMJ6DciAmnUeZXCxK612frNg0_rg11MCcfFuS7nh-SEJagXL-btgpaMj5da94I92X5bu3_RVWCDUKItU_qPKFoo1r5fJVdqw8Z2e-DvzWB3JKlcXbxPW8BgZpNMR2HwyqUhelkh_bMlxwWpFo0kQU-73-VV0SAhBHh3yWQKG7NJAE-BqhtUYAMDYJb-dLKd_R8uIe3hjGeVCesuFfJ9Ms6Q-llK-a3vwgf2ib941q3n-oIjDXWxLD6wprhqlm4WGdbNIaGf6w-QFetsxkPlyZ4NjNOV9JMrUCH_Ihg2PE3yF8rUN8v1euhvb5ty5AgLHPkDuF50vrh3ulsYqNFCcQobKw3k-oB4VMhWgLR3cn8VgN-0lGE1VkiqaGpT8zvIrkBBzWUmkWi1-ZYIsJGjiZR3m00 "Node and NodeStream")

<details>
<summary>plantuml source</summary>
<p>

```
interface Node {
    NodeStream<Node> asStream()
    NodeStream<Node> children()
    NodeStream<Node> descendants()
    NodeStream<Node> descendantsOrSelf()
    NodeStream<Node> ancestors()
    NodeStream<Node> ancestorsOrSelf()

    NodeStream<R> children(Class<R> rClass)
    NodeStream<R> descendants(Class<R> rClass)
    NodeStream<R> ancestors(Class<R> rClass)
}

interface NodeStream {
    Stream<@NonNull T> toStream()
    NodeStream<R> flatMap(Function<? super T, ? extends @Nullable NodeStream<? extends R>> mapper)
    NodeStream<R> map(Function<? super T, ? extends @Nullable R> mapper)
    NodeStream<T> filter(Predicate<? super @NonNull T> predicate)
    NodeStream<T> peek(Consumer<? super @NonNull T> action)
    NodeStream<R> forkJoin(Function<..> first, Function<..> second, Function<..> ... rest)
    NodeStream<T> append(NodeStream<? extends T> right)
    NodeStream<T> prepend(NodeStream<? extends T> right)
    NodeStream<T> cached()
    NodeStream<T> take(int maxSize)
    NodeStream<T> drop(int n)
    NodeStream<T> takeWhile(Predicate<? super T> predicate)

    NodeStream<Node> ancestors()
    NodeStream<Node> ancestorsOrSelf()
    NodeStream<Node> parents()
    NodeStream<Node> children()
    NodeStream<Node> descendants()
    NodeStream<Node> descendantsOrSelf()
    NodeStream<Node> followingSiblings()
    NodeStream<Node> precedingSiblings()
    NodeStream<R> children(Class<R> rClass)
    NodeStream<R> descendants(Class<R> rClass)
    NodeStream<R> ancestors(Class<R> rClass)
    NodeStream<T> filterNot(Predicate<? super @NonNull T> predicate)
    NodeStream<T> filterMatching(Function<? super @NonNull T, ? extends @Nullable U> extractor, U comparand)
    NodeStream<R> filterIs(Class<R> rClass)
    NodeStream<T> filterNotMatching(Function<? super @NonNull T, ? extends @Nullable U> extractor, U comparand)

    void forEach(Consumer<? super @NonNull T> action)
    int count()
    boolean nonEmpty()
    boolean isEmpty()
    boolean any(Predicate<? super T> predicate)
    boolean none(Predicate<? super T> predicate)
    boolean all(Predicate<? super T> predicate)
    T get(int n)
    T first()
    Optional<T> firstOpt()
    T first(Predicate<? super T> predicate)
    R first(Class<R> rClass)
    T last()
    R last(Class<R> rClass)
    R collect(Collector<? super T, A, R> collector)
    List<T> toList()
    List<R> toList(Function<? super T, ? extends R> mapper)

    NodeStream<T> of(@Nullable T node)
    NodeStream<T> fromIterable(Iterable<@Nullable T> iterable)
    NodeStream<T> ofOptional(Optional<T> optNode)
    NodeStream<T> of(T... nodes)
    NodeStream<T> union(NodeStream<? extends T>... streams)
    NodeStream<T> union(Iterable<? extends NodeStream<? extends T>> streams)
    NodeStream<T> empty()
}
```

</p>
</details>


Many complex predicates about nodes can be expressed by testing the emptiness of a node stream.
E.g. the following tests if the node is a variable declarator id initialized to the value `0`:

Example:

```java

     NodeStream.of(someNode)                           // the stream here is empty if the node is null
               .filterIs(ASTVariableDeclaratorId.class)// the stream here is empty if the node was not a variable declarator id
               .followingSiblings()                    // the stream here contains only the siblings, not the original node
               .filterIs(ASTVariableInitializer.class)
               .children(ASTExpression.class)
               .children(ASTPrimaryExpression.class)
               .children(ASTPrimaryPrefix.class)
               .children(ASTLiteral.class)
               .filterMatching(Node::getImage, "0")
               .filterNot(ASTLiteral::isStringLiteral)
               .nonEmpty(); // If the stream is non empty here, then all the pipeline matched
```

### Description of Node API

Package: **net.sourceforge.pmd.lang.ast**

Implementation: see [#2172 [core] Deprecate jjtree methods from the Node interface](https://github.com/pmd/pmd/pull/2172)

The naming of the methods `jjt*` was bad, since these methods indicate, they are from javacc, while we as PMD own
these methods and javacc is a implementation detail.

The purpose of the **Node API** is

* Tree traversal
* XPath support
* Location metadata

#### Tree traversal

Navigate the AST. This is an alternative way to **NodeStream API** for convenience.

```
Node getParent()
Node getChild(int index)
int getNumChildren()
int getIndexInParent()
Iterable<? extends Node> children()

Node getNthParent(int n)
T getFirstParentOfType(Class<T> parentType)
List<T> getParentsOfType(Class<T> parentType)
T getFirstParentOfAnyType(Class<? extends T>... parentType)

T getFirstChildOfType(Class<T> childType)
List<T> findChildrenOfType(Class<T> childType)
T getFirstDescendantOfType(Class<T> descendantType)
List<T> findDescendantsOfType(Class<T> targetType)
List<T> findDescendantsOfType(Class<T> targetType, boolean crossFindBoundaries)
boolean hasDescendantOfType(Class<T> type)
```

#### XPath support

Describes nodes in a form understandable by XPath expressions.

```
String getXPathNodeName()
Iterator<Attribute> getXPathAttributesIterator()
```

#### Location metadata

Provides access to the location of the node in the source code.

```
int getBeginLine()
int getBeginColumn()
int getEndLine()
int getEndColumn()
```

TODO: This should be changed to provide higher level access to location metadata, e.g. `Location getLocation()`
with location having access to line-based-location and offset-based-location.

See also "Document API" (`net.sourceforge.pmd.document`) and RegionByLine/RegionByOffset.

#### Data Map

TODO...

## Symbol (Table) API

`net.sourceforge.pmd.lang.java.symbols`

TODO...

## (Rule) Properties API

TODO...

## Metrics API

*   Caching is now on the nodes, this is implemented on master. Subsequent API removal has been done on 7.0.x.
    * https://github.com/pmd/pmd/pull/2241
    * https://github.com/pmd/pmd/pull/2292
*   It's possible that the framework will be further changed, for example to stop limiting each language to 2 node types for metrics, which is an artificial limitation. See https://github.com/pmd/pmd/pull/2292#discussion_r396693472

## Dataflow API

*   TODO...

## Properties for Renderer/Formatter API

TODO...


## Language implementations

* PMD publishes an API to implement new languages
* For a package `p` for a feature (eg rule violations):
  * published API are in `p`
    * This should be enough to understand what the feature does while browsing javadocs
    * eg the interface RuleViolation, ViolationSuppressor
  * implementation classes that we publish and support for language implementations to use are in `p.impl`
    * these are classes that are irrelevant to understanding the API, but ease implementation/ share behaviour
    * eg the DefaultRuleViolationFactory, the RuleViolationFactory interface (if we need it anyway)
  * internal API, that `p.impl` is built upon, or that we don't want to publish yet are in `p.internal`

* PMD should offer minimal extension points
  * Prefer composition to inheritance (ie prefer aggregating many small, orthogonal services instead of extending a big base class)
  * For example, providing custom ViolationSuppressors and ViolationDecorators is better than extending `RuleViolationFactory` and `RuleViolation`

* The *only* service that is truly required for a PMD language implementation is a Parser
  * The Parser interface should be simplified to just `RootNode parse(DataSource source, LanguageVersion version);`
    * Many Parsers don't expose a tokenizer, and that's only relevant for CPD, so should be another extension point


## Spitballing on the programmatic usage of PMD

* General observations
  * RuleContext is an internal detail, one should not have to provide it themselves
  * RuleContext is stateful but doesn't need to be (language version + file name are properties of the nodes)
  * SourceCodeProcessor is a mess (+ we have PMDTask, AbstractPMDProcessor and its implementations), it's really difficult to know how to launch PMD
  * Most of the times a user doesn't need a Report, the renderer could just append a violation to the output stream 

* PMD at its core boils down to a function `(files, rules) -> violations`
* Of course as input it also takes more configuration, eg number of threads wanted, classloader, language versions to use etc
* On a higher level we can also ignore the "return type" of the function type above, and instead use listeners to handle violations as they come. We already have this concept: ThreadSafeReportListener

Consider enriching this interface and making it more central to the API, eg:
```java
// this listens to an analysis
// example implementations: 
//  * appending to a Report
//  * forwarding to a Renderer
//  * teeing to several listeners
//  * synchronized wrapper (makes a listener thread safe)
interface PmdAnalysisListener {
    void handleViolation(RuleViolation)
    void handleSuppressedViolation(SuppressedViolation)
    void handleError(ProcessingError)
}

// now rulecontext doesn't store language version or file name
// it's just the API to create violations and forward to the listener
class RuleContext {
   // this listener creates the result of the analysis 
   PmdAnalysisListener listener;
   

   void addViolation(node, message, messageArgs) {
       var v = createViolation(node, message, messageArgs);
       var suppressed = node.getLanguage().getViolationSuppressor().suppressOrNull(v);
       if (suppressed != null) 
        listener.handleSuppressedViolation(suppressed)
       else
        listener.handleViolation(v);
   }

   // + overloads for convenience
}
```

A rule implementation could look like: 

```java

class SomeRule {
    void visit(Node n, RuleContext ctx) { // (we don't have to keep the parameters as Object, would be safer if it was RuleContext).
        if (n is violation)
            ctx.addViolation(n, ...)
    }
}
```


Calling PMD could look like:
```java

var report = new Report()
var renderer = new HtmlRenderer()
var files = PmdFiles.collectFromDirs(dirnames)
var ruleset = RuleSetFactory.parse(url)

var listener = PmdAnalysisListener.tee(report.listener(), renderer.listener())

var extraConfig = ExtraConfig.DEFAULT.withThreads(4)
                                     .withClasspath(someClassPath)
                                     .useLanguageVersion("java", "8")
                                     .addExtension("xml", ".fxml")
                                     // logging options, etc

PMD.call(files, ruleset, listener, extraConfig)

// when this returns the result is both the output of the renderer and the stuff in the Report
```


```java

void callPmd(files, ruleset, listener, extraConfig) {
   var rc =  new RuleContext(PmdAnalysisListener.threadSafe(listener))
   var buckets = partitionFiles(files, extraConfig.numThreads) 
   var tasks = buckets.map { bucket -> new PMDTask(bucket, rc, ruleset.deepCopy()) }
   startAll(tasks)
   join(tasks)
}
```

#### Parser API

* ParsingOptions is useless
  * Used atm for suppressMarker
  * in Javascript for Rhino Version -> convert to LanguageVersion
  * in XML for XML parser options -> figure out common denominator
* Deprecate `Rule::getParserOptions`  
* `Parser::parse` could use much more data
  * Suppress marker
  * LanguageVersion
  * TextDocument(filename + Reader + line mapper, etc)
  * Semantic logger
    * `semanticError(node, “....”)`/warning/etc
    * `benchmark(“...”, () -> { /*action*/ })`  -> this is public api for language impls
  * -> wrap all this into a ParsingTask or something

* Return a RootNode which knows about its TextDocument, LanguageVersion, etc
* Replace processing stages

#### Rulechain revamp

```java


class TreeIdx {
   RootNode root;
   Map<String, List<Node>> byName;
   Map<Class, List<Node>> byClass;
}


class RuleNodeSelector {
 abstract List<Node> selectInTree(TreeIdx);

 class StringSelector extends ... {
      List<Node> selectInTree(TreeIdx) {
         idx.byName().get(“PrimaryExpr”);
     }
 }
 class RootSelector extends ... { }
}

// Replaces Rule::getRulechainVisits
Rule::getSelector(): RuleNodeSelector
// Replaces Rule::apply
Rule::apply(Node, RuleContext) { }


// Reimplement Ruleset::apply
RuleSet::apply(RootNode n, RuleContext ctx) {
   TreeIdx idx = indexTree(n);
   this.foreach { rule ->
      List<Node> todo = rule.getSelector().selectInTree(idx)
      todo.foreach { node -> 
        try {
          rule.appy(node, ctx);   
        } catch (_) {
            ctx.handleError(_)
        }
      }
   }
}  
```

Missing lifecycle methods in `Rule`:
* Rule::beforeAllFiles
* Rule::afterAllFiles
* Rule::beforeFile (currently start())
* Rule::afterFile (currently end())

TODO figure out parameters for these methods

## Open questions

# Deprecated APIs

## pmd-apex

### For internalization

- [ ] net.sourceforge.pmd.lang.apex.ast

## pmd-core

### For removal
*   RulesetWriter: do we really need that? It will be a pain to update during the schema update process
    *   Yes, remove
*   The “dump façade”. I don’t really see much use to it tbh, and if we want to inspect nodes there’s the designer
    *   Yes, remove.
    *    :white_check_mark: Done with [#1801](https://github.com/pmd/pmd/pull/1801)
    *   :white_check_mark: Marked as deprecated with [#1806](https://github.com/pmd/pmd/pull/1806)
*   Package net.sourceforge.pmd.util.filter:
    *   Based around an equivalent to java.util.function.Predicate, can be replaced by that one
        *   Make it private, maybe remove in 7.0.0, if we don’t need it anymore
*   PMD.getUriDataSources:
    *   public static List<DataSource> getURIDataSources(String uriString) throws PMDException {
    *   Only a helper method, could be private
        *   private
*   PMDException
    *   Its defining feature is the “severity” of the error, but this is not used once in our codebase.
    *   It’s used very inconsistently within PMD
        *   Yes, remove it
*   Language interface:
    *   getRuleChainVisitorClass() -> there should be a method ‘RulechainVisitor getRuleChainVisitor()’ instead to avoid instantiating it via reflection
        *   Yes
*   LanguageRegistry:
    *   getInstance() -> I think at this point it’s quite clear that it’s a utility class since all methods are static, and getInstance() should be removed.
        *   Yes
    *   commaSeparatedTerseNamesForLanguageVersion, commaSeparatedTerseNamesForLanguage -> these are not generic enough to be on there, they are also used at most once or twice across PMD, could be inlined at call sites
        *   Yes, they are at least private API.
*   findWithRuleSupport -> CPD-only languages should not provide    net.sourceforge.**pmd**.lang.Language as a service, they have zero use and the modules already provide a net.sourceforge.pmd.**cpd**.Language
    *   See eg the C++ language module, it provides implementations for CppHandler, CppParser, etc which only throw UnsupportedOperationExceptions
    *   The LanguageRegistry should only provide a collection of fully supported PMD languages, but these dummy implementations clutter it.
    *   Yes, deprecate for removal
*   net.sourceforge.pmd.util.log.PmdLogFormatter (unused)
    *   Yes, deprecate for removal
*   [#1550 Deprecate StatisticalRule](https://github.com/pmd/pmd/issues/1550)<br>
    All of net.sourceforge.pmd.stat, net.sourceforge.pmd.lang.rule.stat, and their language specific base classes. StatisticalRule is superfluous, and existing rules may be rewritten more clearly without it.
    *   Remove
*   net.sourceforge.pmd.rule.ImportWrapper
    *   Should be moved to pmd-java, it’s language specific
    *   Yes :)
*   Rule interface:
    *   getRuleClass/setRuleClass -> This is just getClass().getName(), and shouldn’t ever be set
        *   Yes, remove
    *   getParserOptions -> supporting rules with different parser options has never been implemented and would require several parsing phases if options conflict between rules -plus it’s probably not useful. I think it’s safe to say this is never going to see light
        *   used in XmlXPathRule
        *   but no implementation that would use XmlParserOptions…
        *   Deprecate it for removal
    *   addRuleChainVisit(String) -> unsafe since we don’t use a Class, and the implementation is wonky. Better keep to the version taking a Class parameter
        *   Yes

### For internalization

*   All net.sourceforge.pmd.util
*   net.sourceforge.pmd.ant.(SourceLanguage | RuleSetWrapper)
*   net.sourceforge.pmd.ant.Formatter
*   net.sourceforge.pmd.lang:
    *   LanguageFilenameFilter
    *   XPathHandler -> exposes implementation details, and not useful to an end-user
    *   BaseLanguageModule
    *   AbstractLanguageVersionHandler
    *   AbstractParser
    *   DataFlowHandler
    *   Basically we can’t expect many other custom language implementations out there, so I’d rather most of the implementation details to be better in an internal package
*   net.sourceforge.pmd.rule:
    *   AbstractRuleChainVisitor
    *   AbstractRuleViolationFactory
    *   Do we really need to publish the interface RuleChainVisitor? It seems to me that that is very implementation-specific. Ideally the Rulechain would happen transparently to users.
*   All of net.sourceforge.pmd.processor, plus SourceCodeProcessor
    *   We should propose a simpler API to process some source and hide those as implementation details. Usage of MultiThreadProcessor vs MonoThreadProcessor could be hidden behind a method which specifies the number of threads, PmdThreadFactory could be hidden inside MultiThreadProcessor, etc
*   Rule interface:
    *   setLanguage, setMinimumLanguageVersion, setMaximumLanguageVersion -> No rule supports a change to its language. net.sourceforge.pmd.lang.rule.ImmutableLanguage is in that sense redundant, and is implemented by every abstract rule class so could be removed
*   net.sourceforge.pmd.rules.(RuleFactory | RuleBuilder)
    *   The current classes are there to help RulesetFactory. I see a use case for having a rule builder as public API (eg to build UIs), but this one takes only string arguments and is overall made to agree with the parsing done by RuleFactory, so is probably not made to be published
*   net.sourceforge.pmd.lang.ast
    *   AbstractTokenManager
*   All the implementation of the XPath support
*   All of the implementations of language-specific analysis passes like symboltable, typeresolution, etc. Only user-facing things should be published API, like eg interfaces, but not abstract classes, or visitors
    *   In particular, all of net.sourceforge.pmd.lang.dfa (pmd-core) should be deprecated. No user rule should depend on that framework.

## pmd-java

### For removal

*   In AbstractJavaRule:
    *   getDeclaringType, isSuppressed, isQualifiedName, importsPackage: not used or barely used and don’t apply to all rules
    *   visitAll should be internalized
*   Base rule classes ([#971 Deprecate overly specific base rule classes](https://github.com/pmd/pmd/issues/971))
    *   AbstractCommentRule
        *   assignCommentsToDeclarations could be made into an optional AstProcessingStage activated by comment rules instead of manually assigning comments on visit(ASTCompilationUnit)
        *   The rest of the functionality can be moved to the AST, like for CommentUtilAbstractInefficientZeroCheck -> way too specific, and a better AST structure for expressions will remove the need to do something like that
    *   AbstractJavaMetricsRule -> not specific to metrics, plus I think these added “visit” methods that were not on JavaParserVisitor could be moved to JavaParserVisitorAdapter directly
    *   AbstractOptimizationRule -> not useful at all, the method “assigned” could be moved on VariableDeclaratorId as “isEffectivelyFinal” or something.
    *   AbstractPoorMethodCall -> not generic enough, extended by only one rule
    *   AbstractStatisticalJavaRule -> since we remove StatisticalRule
    *   AbstractSunSecureRule
        *   isField and isLocalVariable can be superseded by improvements to the symbol table
        *   The rest can be moved to the rule that use it, but has no use being shared
*   net.sourceforge.pmd.lang.java.(AbstractJavaHandler | AbstractJavaParser)
    *   These only have one extending class and it’s realistically not useful to abstract them

### For internalization

- [x] net.sourceforge.pmd.lang.java.ast
    *   All abstract classes for nodes
    *   All node constructors
    *   All setters that can be made package-private
    *   see [#1846 Deprecate AST internal API](https://github.com/pmd/pmd/pull/1846)

## pmd-javascript

### For internalization

- [ ] net.sourceforge.pmd.lang.ecmascript.ast

## pmd-jsp

### For internalization

- [ ] net.sourceforge.pmd.lang.jsp.ast

## pmd-plsql

### For internalization

- [ ] net.sourceforge.pmd.lang.plsql.ast

## pmd-visualforce

### For internalization

- [ ] net.sourceforge.pmd.lang.vf.ast

## pmd-vm

### For internalization

- [ ] net.sourceforge.pmd.lang.vm.ast

## pmd-xml

### For internalization

- [ ] net.sourceforge.pmd.lang.xml.ast
