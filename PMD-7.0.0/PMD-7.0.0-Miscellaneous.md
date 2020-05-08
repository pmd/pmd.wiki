Main Issue: ??

# Status

*   unclear

# What's left to do

*   unclear

# Related issues

*   [ ] [[all] Use slf4j #896](https://github.com/pmd/pmd/issues/896)
    *   Decide on the logging backend (log4j, logback, ...) and provide a default runtime + test
        configuration
    *   Integrate it into the CLI flags (`-debug`)
    *   Create a custom PMD rule to avoid usage of java.util.logging - only slf4j should be allowed
    *   Refactor logging statements (split into tasks for each pmd module)

-----

# First details


*   Migration Tool PMD 6->7?

## Language Specific Improvements
This includes changes to the AST.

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
