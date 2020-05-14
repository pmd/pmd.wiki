Main Issue: ??

# Status

*   2020-05-14: first proposal of tasks to be done. 1 done, 8 open.

# Tasks
-   [x] [[java,apex] Remove deprecated and unused rules #2022](https://github.com/pmd/pmd/pull/2022)
    
-   [ ] [[all] Use slf4j #896](https://github.com/pmd/pmd/issues/896)
    *   Decide on the logging backend (log4j, logback, ...) and provide a default runtime + test
        configuration
    *   Integrate it into the CLI flags (`-debug`)
    *   Create a custom PMD rule to avoid usage of java.util.logging - only slf4j should be allowed
    *   Refactor logging statements (split into tasks/PRs for each pmd module)
-   [ ] Code update to Java8
    *   Switch to Java 8 as minimum runtime. Code upgrade to use Java 8…
    *   e.g using lambdas, streams, where useful
    *   that's a general task
-   [ ] Minor license switch: From "BSD-style" to standard BSD license
    
    These are the changes:
    
    *   Use "PMD Development Team" as copyright owner instead of InfoEther
    *   Remove the "advertising clause" that requests to mention
        "This product includes software developed in part by support from the Defense Advanced
        Research Project Agency (DARPA)". That's long history.
    *   Adjust file headers to use SPDX identifier, see https://spdx.org/licenses/ and  https://spdx.dev/ids/
        
        Example: `// SPDX-License-Identifier: BSD-3-Clause
    *   Possible Licenses: https://spdx.org/licenses/BSD-3-Clause.html or https://spdx.org/licenses/BSD-2-Clause.html

-   [ ] \[plsql] Document DBURI data source possibility
    
    It is possible to check code that is stored in the database directly with PMD.
    That feature is however not document and it is untested.
    
-   [ ] [[javascript] Update Rhino library #699](https://github.com/pmd/pmd/issues/699)
    
-   [ ] [[apex] Apex should only have a single RootNode #1937](https://github.com/pmd/pmd/issues/1937)
    
-   [ ] \[apex] AST cleanups
    *   make `ApexNode.getNode()` package-private
    *   On `ASTLiteralExpression.getLiteralType()`, we expose a Jorje-internal Enum. Using this, makes the rule
        again dependent on jorje. Same with `ASTBooleanExpression.getOperator()`.
    *   the class `apex.rule.security.Helper` provides many utility methods for generating a fully
        qualified name of variables, fields, methods. They use the format "<defining_type>:<name>".
        I'm wondering, whether this actually works here in PMD, if Class A references Class B,
        but we let parse the files separately. I guess, the parser then doesn't resolve this?
    *   Expose the "definingType" on the AbstractApexNode: Each jorje node has a reference to its
        defining type, which holds information about the compilation unit name.
    *   AnnotationSuppressionUtil, similar like
        [#1927 [java] Refactor annotation suppression](https://github.com/pmd/pmd/pull/1927),
        since `CanSuppressWarnings` is deprecated.

-   [ ] Migration Tool PMD 6 --> 7
    
    That depends on [[PMD 7.0.0 Documentation|PMD-7.0.0-Documentation]] / Migration Guide.
    If something can be automated, it's maybe worth it. But maybe, we don't need it, if most of the
    simple stuff can be done already on PMD 6 by fixing deprecation warnings.

# Out of Scope

That probably out of scope for PMD 7

*   [#1500 Rework grammar for better maintainability](https://github.com/pmd/pmd/issues/1500)




