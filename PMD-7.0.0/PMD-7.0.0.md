This page collects features considered for the next major release PMD 7.0.0.

Milestone: https://github.com/pmd/pmd/milestone/19

---

**General Info**

Development happens on branch [pmd/7.0.x](https://github.com/pmd/pmd/tree/pmd/7.0.x).
The goal is, to keep this branch stable and buildable and working.

* Build artifacts: <https://sourceforge.net/projects/pmd/files/pmd/7.0.0-SNAPSHOT/>
* Current produced documentation is here: <https://docs.pmd-code.org/pmd-doc-7.0.0-SNAPSHOT/>

If a feature/change is bigger than one PR, then an extra branch must be used, which
can be broken. E.g. changing the grammar most likely breaks the rule, but fixing
the rule immediately does not always make sense, if the grammar changes are not done
yet. So, on the branch, the grammar changes would be done in multiple chunks and
after that the rules would be fixed. Only then, the extra branch might be merged
back to pmd/7.0.x. During that, pmd/7.0.x is open for other unrelated changes.

---

# Work Streams

## API
*   Deprecation, Internalization (@InternalApi), Public API
    *   Overview: [[PMD 7.0.0 API|PMD-7.0.0-API]]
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

## Internal implementation of source processing

Is this maybe part of language module api?

*   [ ] Document plan around source processing stages
    *   [x] [#1426 [core] Abstract away optional AST traversals (first step)](https://github.com/pmd/pmd/pull/1426)
    *   [ ] [#1796 [core] Wire processing stages into SourceCodeProcessor](https://github.com/pmd/pmd/pull/1796)
*   Analysis context? Might be helpful with [#1371 [RFC] [POC] - report missing classes](https://github.com/pmd/pmd/pull/1371)
*   Rule chain -> performance

## Documentation
*   More step by step guides
    *   TOOD: which ones are missing?
*   Add gradle docu
    *   We have ant and maven examples, but gradle is missing
*   Migration Guide: Upgrade PMD 6 -> 7
*   Improved rule overview (selecting by labels, grouping, etc.), search by keyword, etc.
    *   Currently rules are only grouped by category. Additional groupings would be great.
*   Rule documentation with properties examples [#1712 Produce rule documentation with properties](https://github.com/pmd/pmd/issues/1712)
*   Documentation about the designer & stuff
*   XPath: Functions and Versions
*   Floating TOC on the right
    *   E.g. this: https://afeld.github.io/bootstrap-toc/
*   Better documentation of internals
    *   Usage of [plantuml](http://en.plantuml.com/), e.g. via https://github.com/yegor256/jekyll-plantuml
* See also https://github.com/pmd/pmd/wiki/Roadmap-and-future-directions#better-documentation
*   More concrete examples/use cases, e.g. `-min` cli parameter.
*   Compatibility Notes PMD 6 -> PMD 7:
    *   For the statistical rules (like NcssCount, ExcessivePackageBodyLineCount, ...) the parameter "minimum"
        is now an integer and not a decimal anymore. See [#2005](https://github.com/pmd/pmd/pull/2005),
        [#1772](https://github.com/pmd/pmd/pull/1772), [#1750](https://github.com/pmd/pmd/pull/1750).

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

*   Java
    *   Grammar changes: see [[Java changes|PMD-7.0.0-Java]]
    *   Symbol table
        *   [#1566 Symbol reference framework](https://github.com/pmd/pmd/pull/1566)
    *   Data flow
    *   Type resolution: report missing classes / incomplete auxclasspath #1371
    *   Drop parsing support for Java <= 1.5?

        Should we stop supporting java versions <= 1.5 ? The fact that “assert” and
        “enum” are not tokens in our grammar makes many parts of it wonky. Public
        support for 1.5 ended in 2009, paying customer support in 2015.

        ->Yes, let's remove support for it in PMD 7. If someone needs Java 1.5,
        there is still PMD 6.x available.

        enumLookahead() seems like a bit of overkill, can it use Modifiers somehow?
    *   Rule updates (deprecations, etc..)
        *   [UseObjectForClearerApi](https://pmd.github.io/latest/pmd_rules_java_design.html#useobjectforclearerapi):
            Deprecate in favor of [ExcessiveParameterList](https://pmd.github.io/latest/pmd_rules_java_design.html#excessiveparameterlist), which is even configurable.
            See also discussion at [#1752](https://github.com/pmd/pmd/pull/1752).
        *   [AvoidFinalLocalVariable](https://pmd.github.io/latest/pmd_rules_java_codestyle.html#avoidfinallocalvariable):
            Deprecate because it does not make much sense. See discussion at [#1482](https://github.com/pmd/pmd/pull/1482) and [#811](https://github.com/pmd/pmd/issues/811).
        *   [SimplifyStartsWith](https://pmd.github.io/latest/pmd_rules_java_performance.html#simplifystartswith): This might not be a performance benefit anymore. The suggested code is not only to so readable but also prone to IndexOutOfBounds - see [#1868](https://github.com/pmd/pmd/issues/1868).
        *   [#2022 [java,apex] Remove deprecated and unused rules](https://github.com/pmd/pmd/pull/2022)
        *   [#1609 [java] Drop AtLeastOneConstructor](https://github.com/pmd/pmd/issues/1609) - maybe. Need to understand the motivation behind the rule. Seems to be just style.
        *   AvoidLiteralsInIfCondition: Change default value of property "ignoreExpressions" - see [#2150](https://github.com/pmd/pmd/pull/2150)
        *   Unused rules (rules that have not been referenced by any ruleset) have been removed: [#2022](https://github.com/pmd/pmd/pull/2022). The list of rules is maintained here: https://github.com/pmd/pmd/wiki/Project-Ideas-%5BMature%5D#new-rules
*   PLSQL
    *   [#1500 Rework grammar for better maintainability](https://github.com/pmd/pmd/issues/1500)
    *   Document+Test DBURI data source possibility
*   JavaScript
    *   Rhino update
*   Apex
    *   make `ApexNode.getNode()` package-private
    *   [#1937 [apex] Apex should only have a single RootNode](https://github.com/pmd/pmd/issues/1937)
    *   On `ASTLiteralExpression.getLiteralType()`, we expose a Jorje-internal Enum. Using this, makes the rule again dependent on jorje. Same with `ASTBooleanExpression.getOperator()`.
    *   the class `apex.rule.security.Helper` provides many utility methods for generating a fully qualified name of variables, fields, methods. They use the format "<defining_type>:<name>". I'm wondering, whether this actually works here in PMD, if Class A references Class B, but we let parse the files separately. I guess, the parser then doesn't resolve this?
    *   Expose the "definingType" on the AbstractApexNode: Each jorje node has a reference to its defining type, which holds information about the compilation unit name.
    *   [#2022 [java,apex] Remove deprecated and unused rules](https://github.com/pmd/pmd/pull/2022)
    *   AnnotationSuppressionUtil, similar like [#1927 [java] Refactor annotation suppression](https://github.com/pmd/pmd/pull/1927), since `CanSuppressWarnings` is deprecated.
*   Quickstart rulesets / use case rulesets

## Internal Improvements
*   Code update to Java8 (e.g using lambdas, streams, where useful)
    *   Switch to Java 8 as minimum runtime. Code upgrade to use Java 8…
*   Cleanups
    *   remove ASM dependency
    *   Cleanups would be welcome for ConstructorCallsOverridableMethod and DoubleCheckedLocking
*   License - “PMD BSD License” to “Simple BSD”...?
*   Logging
    *   Use slf4j api for logging instead of java.util.logging directly
    *   [#896 Use slf4j](https://github.com/pmd/pmd/issues/896)
*   Need a JUnit test to check for "dead" Rules, that is those not used by any RuleSet.
*   Rule JUnit tests should verify the Test class follows expected naming conventions just like the Rules need to.

## Features
*   XPath 3 support
*   Migration Tool PMD 6->7?
*   New Logo
    *   [#1663 Call For Logo](https://github.com/pmd/pmd/issues/1663)
    *   [#1931 [all] Integrate new PMD logo](https://github.com/pmd/pmd/issues/1931)
*   ANTLR support

**Key Feature List** of PMD in general
*   Custom rules
*   XPath
*   share rulesets (cli, maven, ...)
*   AST - expressive, higher-level than spotbugs
*   multiple languages

# More Ideas

but probably out of scope.

TODO: merge with roadmap / future directions

## Renderers / Report formats
*   Report format ([#1286 Export Supporting JSON Format](https://github.com/pmd/pmd/issues/1286))
*   HTML renderer with linkPrefix should support github. e.g. it currently adds always the file-extension ".html". Ideally one could configure directly the github repo base url.

## Other

*   Jenkins integration tests/samples
*   Groovy rules (@rsoesemann)
*   Complete language support for cpd only languages (e.g. swift…)
*   autofixes (see also [#693 Autofixes feature development](https://github.com/pmd/pmd/issues/693))
*   some kind of universal AST -> rules for more than one language
*   Simple PMD GUI / Web GUI?
*   Multifile analysis
    *   Generic ClassCounterRule? Counts the number of classes within the project being analyzed. Some kind of metric?
*   Type of rules
    *   Parsed
        *   Java implementation
        *   XPath
        *   Groovy script
    *   Tokens?
    *   File based (no parsing, plain text - e.g. regex)
*   Mixing languages [#237 RFC: Analyzing embedded snippets from other languages](https://github.com/pmd/pmd/issues/237)
    *   Java + javadoc
    *   Regex (in Pattern.compile(“..”), depends on host language)
    *   jsp, html, javascript
    *   visualforce + javascript
*   CPD on a single file
*   Implement missing rules (e.g. look at the GSoC proposed project)
*   Maybe rewrite CPD GUI in JavaFX?
*   RuleSet Editor? / Webapp
    *   Could be a project on its own...
*   RuleSet Migration Tool
*   Would it be possible to create slim bin archives on demand, e.g. allow the user to select the modules they want to include, and based on that pack an archive, caching it if it was already built? On github pages? On our own web server?
