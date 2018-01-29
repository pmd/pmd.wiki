This document provides brief descriptions of candidate projects that are still in their inception stage. As such, the exact scope, expected output and required knowledge to tackle such projects may still be unknown.

Once mature, these ideas are promoted to [this document](https://github.com/pmd/pmd/wiki/Project-Ideas-%5BMature%5D)

# Table of Contents

*   [Data Flow Analysis and Control Flow Graph](#data-flow-analysis-and-control-flow-graph)
*   [Add Support for TypeScript](#add-support-for-typescript)
*   [Dead Code Detection](#dead-code-detection)
*   [Clean Code Ruleset](#clean-code-ruleset)
*   [Multiple languages mixed](#multiple-languages-mixed)
*   [UI - New improved Designer](#ui---new-improved-designer)
*   [UI - RuleSet Builder](#ui---ruleset-builder)
*   [Support Java 10](#support-java-10)
*   [Security Rules for Java](#security-rules-for-java)
*   [Support Language Server Protocol](#support-language-server-protocol)
*   [Multifile Analysis](#multifile-analysis)



# Data Flow Analysis and Control Flow Graph

Raik Schroeder, a graduate student at [Fachhochschule Stralsund](http://www.fh-stralsund.de/) has written a DFA layer that should enable
us to write some more complicated rules - stuff like common subexpression elimination, loop invariant code motion
(and code hoisting suggestions), shrink wrapping, and partial redundancy elimination. The code is currently
in the [net.sourceforge.pmd.lang.java.dfa](https://github.com/pmd/pmd/tree/master/pmd-java/src/main/java/net/sourceforge/pmd/lang/java/dfa) packages, and we're going through it now figuring out what rules we can write
that use it.  We should be able to use it to simplify some current rules, as well.

The Data Flow Analysis framework needs a revamp, since it has not been updated for java > 1.5 (e.g. it doesn't support foreach loops). There are a number of existing issues and areas of improvement yet to be explored.

Ideas:
*   Improve tools to visualize and develop rules based on DFA
*   Bug fixing:
    *   [#174 SingularField rule incorrectly reported violated with switch in method that both assigns and reads field](https://github.com/pmd/pmd/issues/174)
    *   [#1190 False "UR Anomaly" from DataflowAnomalyAnalysis rule](https://sourceforge.net/p/pmd/bugs/1190/)
    *   [#1487 DFA don't search to the end of large functions](https://sourceforge.net/p/pmd/bugs/1487/)
    *   [#1383 Foreach loop flagged as UR anomaly](https://sourceforge.net/p/pmd/bugs/1383/)
    *   [#1264 DataflowAnomalyAnalysis rule does not work for Enum Types](https://sourceforge.net/p/pmd/bugs/1264/)
    *   [#1260 Data Flow Analysis misses definitions and references to loop variable](https://sourceforge.net/p/pmd/bugs/1260/) (might be duplicate of #1383)
    *   [#1024 DFA analysis](https://sourceforge.net/p/pmd/bugs/1024/) (might be already fixed, see #1487)
    *   [#874 Incorrect DD-Anomaly for arrays ](https://sourceforge.net/p/pmd/bugs/874/)
    *   [#707 DataflowAnomalyAnalysis false positive DD ](https://sourceforge.net/p/pmd/bugs/707/)
    *   See [label DFA](https://sourceforge.net/p/pmd/bugs/search/?q=labels:%22DFA%22) 

Taking this concept further to provide a **Control Flow Graph (CFG)**:

*   Determine the call graph (by whom is this method called)
*   Not only within a class, but within the complete analyzed context. E.g., one class calls another class.
*   This allows to develop more complex guarding rules, e.g.: The required check is performed in a super class.
    See the rule [ApexCRUDViolation](https://pmd.github.io/latest/pmd_rules_apex_security.html#apexcrudviolation):
    Before performing a SOQL/SOSL/DML operation, an access check must be done. But this check does not need to be
    in the same class, but can be in a utility class or super class. Having CFG to verify this, will reduce
    false positives reported by this rule.

Implementation thoughts:

*   Could be greedy: Before executing any rules, the control flow graph has been fully established. This way,
    the rules, that opt-in for this feature, would see already the full picture and can make a final decision,
    whether the rule has been violated or not. Pro: simpler for the rules

*   Late binding approach: The call graph is updated with every file, that is analyzed. Rules would only the the call
    graph of the already analyzed files and do not necessarily have a complete picture. This means, the rules
    cannot make a final decision about a violation and need to postpone this. The rules would need to collect
    potential violation candidates. In another run, when the call graph is complete, the rules would be called
    again for the final decision for violations.



**Expected outcome:** *TBD*

**Skills required/preferred:** Java

# Add Support for TypeScript

See <https://sourceforge.net/p/pmd/bugs/1137/>

**Expected outcome:** CPD supports TypeScript and PMD supports TypeScript. A few basic rules have been created.

**Skills required/preferred:**

# Dead Code Detection

Stumbled across [DCD](https://github.com/pmd/pmd/blob/master/pmd-core/src/main/java/net/sourceforge/pmd/dcd/DCD.java) - maybe worth to put forward?

**Expected outcome:**

**Skills required/preferred:**


# Clean Code Ruleset

Provide a preconfigured ruleset which has rules activated, that encourage clean code style. Identify missing rules.
TODO needs more detail...

**Expected outcome:**

**Skills required/preferred:**


# Multiple languages mixed

Some languages, like JSP, allow embedding a different language, e.g. JavaScript.
PMD should not only be able to check the "outer" language, but it should check the "inner" language, too.
So, there is some kind of context switching needed in PMD.

Other examples: PHP, VisualForce, Lightning.

See discussion at: [[core] RFC: Analyzing embedded snippets from other languages (#237)](https://github.com/pmd/pmd/issues/237).


# UI - New improved Designer

The Designer is a UI developer tool, that helps in writing new PMD rules or examine existing rules. It supports all the languages PMD supports and provides the source as an abstract syntax tree (AST). You can write XPath expressions that are executed directly against the AST in order to develop new XPath based rules.

With PMD 6, we have now a JavaFX based Designer which provided a modern base for further enhancements.

Issue [#714](https://github.com/pmd/pmd/issues/714) lists already a couple of improvements.

# UI - RuleSet Builder

If users want to create a custom ruleset (which is recommended), they need to manually compose such a ruleset in a text/xml editor. There is no GUI support at the moment.

The eclipse plugin comes closes to such a UI tool, but it is not very intuitive to use.

A Graphical ruleset builder would support the user in

a) create a custom ruleset using built-in rules
b) configure the rules to their own needs (e.g. set property values, set include/exclude patterns)
c) support custom rules (will need some classpath/classloader magic)
d) validate/migrate old rulesets, e.g. migrating from PMD 5.x to PMD 6, where we moved the rules into categories.

It would allow to simply create your own custom ruleset by selecting the rules you want. Similar like the configuration of checkstyle within eclipse.

# Support Java 10

**Implement Java 10's Local-Variable Type Inference**


**Rationale**

PMD's best supported language is Java. In order to keep this, we want to support the new upcoming Java 10 feature
of Local-Variable Type Inference. This new feature will be shipped with Java 10 (general availability is March 2018).
This project will also improve type resolution, since currently, the types of variable are taken from the
variable declaration till now.

The local-variable inference looks like this:

```
var list = new ArrayList<String>();  // infers ArrayList<String>
var stream = list.stream();          // infers Stream<String>
```


**Impact**

Supporting this new language feature and keeping up-to-date with the Java development helps PMD staying relevant.

**Expected Outcome**

PMD is able to parse new Java 10 source code. The correct type resolution of such local variable is demonstrated in unit and integration tests. Existing rules have been analyzed and adjusted, if they are impacted.

**Desirable Skills**

Java, Understanding compiler construction

**What the student will learn**

Using a fresh Java 10 feature, Dealing with Java Language Specification

**Proposed Mentors**

*   [Andreas Dangel](https://github.com/adangel)

**Stretch goal(s)**

*    Reviewing the current grammar and comparing it with the Java Language Specification. We currently have some certain differences in the AST structure, that is generated by our grammar, which we should fix step by step.
*    Have a look at [Java 11](http://openjdk.java.net/projects/jdk/11/). It might include [JEP 323](http://openjdk.java.net/jeps/323) which combines the new local variable syntax with lambdas.

**References**

*    This project is also in our issue tracker: See [#743](https://github.com/pmd/pmd/issues/743)
*    [JEP 286: Local-Variable Type Inference](http://openjdk.java.net/jeps/286)
*    [Java 10 downloads](http://jdk.java.net/10/) (pre-releases), [Java 10 project](http://openjdk.java.net/projects/jdk/10/)


# Security Rules for Java

We currently have no rule for the security category for Java.

Examples for such:

*   https://github.com/GDSSecurity/GDS-PMD-Security-Rules (Note: this is GPL licensed...)
*   [OWASP](https://www.owasp.org/) provides a top-10 list of security issues (e.g. SQL injection)
*   (In)correct usage of the java cryptography APIs (e.g. hard-coded passwords, usage of weak algorithms, ...)


# Support Language Server Protocol

https://microsoft.github.io/language-server-protocol/

Vision: PMD as a Service.

# Multifile Analysis

Currently PMD analyzes source file by source file. If it would have an overview of the whole project (all files that are being currently analyzed), we could improve

*   Metrics - some metrics depend on the whole project, e.g. they relate the class size to the project size like number of classes.
*   Better symbol analysis:
    
    Currently PMD only looks at one source file at a time. Instead, it should resolve symbols across classes. This
    will eliminate some open bugs and enable a lot more rules to be written. However, it'll taken some doing, because 
    it'll require parsing of class files. Lots of work here.

