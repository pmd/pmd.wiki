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

# Summary of PMD 7

## Main Features

This are the features considered in scope for the first PMD 7 release.

### New Logo

**Rationale:** Modernize the logo, get rid of the gun.

**Status:**

**Details:** [[PMD 7.0.0 New Logo|PMD-7.0.0-New-Logo]]

### API

**Rationale:** Clear separation between API and Implementation. Should help future development.

**Status:**

**Details:** [[PMD 7.0.0 API|PMD-7.0.0-API]]

### Full Antlr Support

**Rationale:** Leverage existing grammars written in Antlr, easier support for new languages.

**Status:**

**Details:** [[PMD 7.0.0 Full Antlr Support|PMD-7.0.0-Full-Antlr-Support]]

### Documentation

**Rationale:** It's the showpiece of PMD, the first thing that is looked at. Must be up to date and near to
complete... e.g. ruleset presentation (tagging, quickstart, ...)

**Status:**

**Details:** [[PMD 7.0.0 Documentation|PMD-7.0.0-Documentation]]

### XPath

**Rationale:** Modernize.

**Status:**

**Details:** [[PMD 7.0.0 XPath|PMD-7.0.0-XPath]]

### Java

**Rationale:** AST simplification, improved type resolution.

**Status:**

**Details:** [[PMD 7.0.0 Java|PMD-7.0.0-Java]]

-----


# Work Streams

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
