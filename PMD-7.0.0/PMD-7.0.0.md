This page collects features considered for the next major release PMD 7.0.0.

Development happens on branch [pmd/7.0.x](https://github.com/pmd/pmd/tree/pmd/7.0.x).

Milestone: https://github.com/pmd/pmd/milestone/19

Details to be filled...

# Work Streams

## API
*   Deprecation, Internalization (@InternalApi), Public API
    *   Overview: [[PMD 7.0.0 API|PMD-7.0.0-API]]
*   API "types"
    *   Language modules ("adding a new language")
    *   Rule ("adding custom rule")
        *   Test framework (pmd-test, pmd-lang-test)
        *   Properties framework
            *   See [[Discussion: property framework|Property-framework-7-0-0]]
        *   XPath, see [[XPath for 7.0.0|PMD-7.0.0-XPath]]
    *   Ruleset management (loading, schema, …)
        *   Goal: better schema validation, e.g. clearly know which attributes are mandatory/optional. Currently 2 use cases are mixed: rule definition, rule reference. Also xpath rules could use some syntactic sugar (currently they are just normal rule definition).
        *   Schema update: [[Schema Version for 7.0.0|Schema-version-7.0.0]]
    *   Programmatic API
        *   users: CLI, maven, eclipse-plugin, ant task (gradle)
        *   think from "how" the API must be used (what would a "perfect" API look like),
            *   then work out what needs to change
        *   report, formatters
            *   properties… on the command line
        *   CLI
            *   I'd like to see more GNU-style command line options, e.g. `--long-options` an `-l` (short ones).
            *   [#1445 Allow CLI to take globs as parameters](https://github.com/pmd/pmd/issues/1445)
        *   [#461 Please externalize the mapping of file extensions to languages as preference file](https://github.com/pmd/pmd/issues/461)
            *   [#1540 Maven POM Rules don't check files named "pom.xml"](https://github.com/pmd/pmd/issues/1540)
        *   Core AST API - see below [Language Specific Improvements](#language-specific-improvements)
    *   API Tooling
        *   We should really consider JApiCmp or similar, see [#494 [core] Adopt JApiCmp to enforce control over API changes](https://github.com/pmd/pmd/issues/494)
    *   [#881 Breaking API changes for 7.0.0](https://github.com/pmd/pmd/issues/881)
    *   [#995 Define clearly private and public API ](https://github.com/pmd/pmd/issues/995)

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

## Language Specific Improvements
This includes changes to the AST.

*   All Languages
    *   setters for the AST nodes should be package private. These are called only during parsing.
    *   deprecate `Node.getImage()` - it is too generic. In each node, it has a different meaning (e.g. variable name, method name, ...).
    *   More useful AST navigation: e.g. a if statement has a condition, so there should be a `getCondition()` which returns the correct child.

*   Java
    *   Grammar / AST changes
        *   Expression changes
        *   ASTLiteral changes: Literal - split it up into StringLiteral, IntegerLiteral, … several subtypes
        *   Expression / LambdaExpression / ConditionalExpression
        *   Type grammar
        *   Switch
        *   BlockStatement + Statement -> interfaces
            *   BlockStatement has an odd hack for class definitions inside methods
        *   Comment
        *   Better support for MethodInvocationExpressions. Currently it's a PrimaryPrefix + PrimarySuffix construct...
        *   See [#1019 Breaking Java Grammar changes for PMD 7.0.0](https://github.com/pmd/pmd/issues/1019)
        * Java Grammar changes (align more closely to JLS)
          *   Making AST simpler, remove unnecessary nodes
              e.g. A = (B | C | D):
              
              A could be a interface, which B,C,D implement
              A is #void -> AST is not so deep
              
              Nodes A = B
        *   AST simpler -> towards Universal AST?
        *   Avoid reliance on the image of nodes. It's not semantic, some getter with a specific name should be used instead. I'd be for deprecating get/setImage from 7.0.0 on, not necessarily removing it.
        *   Does ExtendsList need that 'extendsMoreThanOne' thing?
        *   ClassOrInterfaceBodyDeclaration has a monstrous lookahead to check for enums
        *   ClassOrInterfaceType gloms together dotted names... is that the right thing to do?
            *   [#1150 ClassOrInterfaceType AST improvements](https://github.com/pmd/pmd/issues/1150)
            *   [#1367 Parsing error on annotated subclass](https://github.com/pmd/pmd/issues/1367)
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
*   PLSQL
*   JavaScript
    *   Rhino update
*   Apex
    *   make `ApexNode.getNode()` package-private
    *   On `ASTLiteralExpression.getLiteralType()`, we expose a Jorje-internal Enum. Using this, makes the rule again dependent on jorje. Same with `ASTBooleanExpression.getOperator()`.
    *   the class `apex.rule.security.Helper` provides many utility methods for generating a fully qualified name of variables, fields, methods. They use the format "<defining_type>:<name>". I'm wondering, whether this actually works here in PMD, if Class A references Class B, but we let parse the files separately. I guess, the parser then doesn't resolve this?
    *   Expose the "definingType" on the AbstractApexNode: Each jorje node has a reference to its defining type, which holds information about the compilation unit name.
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
*   New Logo: [#1663 Call For Logo](https://github.com/pmd/pmd/issues/1663)

# More Ideas

but probably out of scope.

TODO: merge with roadmap / future directions

*   full antlr support
*   Jenkins integration tests/samples
*   Groovy rules (@rsoesemann)
*   Complete language support for cpd only languages (e.g. swift…)
*   autofixes (see also [#693 Autofixes feature development](https://github.com/pmd/pmd/issues/693))
*   JSR305 support (@Nullable)
*   some kind of universal AST -> rules for more than one language
*   Report format ([#1286 Export Supporting JSON Format](https://github.com/pmd/pmd/issues/1286))
*   Simple PMD GUI / Web GUI?
*   Multifile analysis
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
*   RuleSet Migration Tool
*   Would it be possible to create slim bin archives on demand, e.g. allow the user to select the modules they want to include, and based on that pack an archive, caching it if it was already built? On github pages? On our own web server?
