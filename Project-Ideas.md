This document provides brief descriptions of candidate projects for undergrad students through programs such as Google Summer of Code, or ITBA's final project.

The objective is to define clearly the objective, identified tasks to perform, and expected output.


**Please note:** This page is work-in-progress

Helpful info: [GSoC Mentoring](http://write.flossmanuals.net/gsoc-mentoring/_draft/_v/1.0/about-this-manual/)


# Full Antlr Support
PMD currently supports languages with grammars built on JavaCC, by providing base AST node classes, and bridging the XPath capabilities of Saxon to the AST.

The purpose of this project is to provide equivalent support for grammars built with Antlr 4. We expect developers to be able to write rules either as AST visitors or XPath expressions with minimum differences to what they currently do for JavaCC. This would allow to fully support languages that are currently only supported for CPD.

Finally, writing a few rules for an Antlr based language under PMD as proof of concept.

**Expected outcomes:** PMD supports one additional language using an [Antlr based grammar](https://github.com/antlr/grammars-v4) with a few rules as proof of concept. Swift would be a good candidate, but others would work too.

**Skills required/preferred:** Java, Understanding compiler construction


# Complete type resolution for Java

For some time PMD has supported Type Resolution, being able to detect the type associated with different nodes in the AST, however, such support for Java is only partial.

The goal of this project is to fully implement Type Resolution for all node with associated types, and write rules demonstrating such support (for instance, implementing rules equivalent to FindBugs [GC_UNRELATED_TYPES](http://findbugs.sourceforge.net/bugDescriptions.html#GC_UNRELATED_TYPES)).

Additionally, it would be interesting to explore changes to how type resolution is performed. Currently a full AST analysis is performed if any rule declares use of type resolution. However, such rules usually care for a small portion of the AST. Changing this full tree analysis to a subtree analysis on demand (with dynamic programming) could speed up execution time by reducing analysis scope.

Ideally, all the features of type resolution, are exposed to XPath based rules as well.

**Expected outcome:** All appropriate nodes of the AST can know their produced types. At least one new rule is produced to shows this working. A proper performance analysis has been performed to consider on-demand type resolution.

**Skill required/preferred:** Java, Understanding compiler construction


# Metrics Framework

PMD currently has a code size ruleset for Java, and a couple extra rules such as `GodClassRule` that detect violations based on metrics. However, this is implemented by the rules themselves in isolation.

The goal would be to provide metrics framework directly into the core to gather metrics on compilation units that can be freely accessible by rules. Extra metrics and rules may be added.

The metric gathering should probably work like DFA and type resolution, on a first stage before rules are applied, and only if any active rules needs it.

The metrics are from the book *"Object-Oriented Metrics in Practice"* (Lanza; Marinescu). There are in total 24 different metrics. As a proof of concept the `GodClassRule` should be refactored to use the new metrics framework and one more rule should be implemented, e.g. to detect Feature Envy methods.

**Expected outcomes:** `GodClassRule` uses the new metrics framework; other rules, that benefit from the framework, have been identified. The metrics framework is documented.

**Skill required/preferred:** Java


# Auto fixable issues

PMD is currently able to traverse the AST to detect issues. Upon doing so, it knows which tokens are involved in the violation, along with the file, lines and columns involved.

The goal of this project is to model fixes for violations, in such way that rules may not only detect violations, but could optionally provide fixes for them.

It would also be needed to implement fixes on a number of existing rules. We could take such fixes from some of the current plugins to bind PMD into some IDEs that already provide them on their own.

These fixes could be exposed on a number of ways:

1.  Through an API, so that IDE integrations can use them.
2.  Through reports, so that tools such as Arcanist can use them.
3.  Directly applied onto the files, when PMD is run with a proper flag.

**Expected outcome:** PMD is capable of providing fixes for violations through reports, applied directly into the codebase through a new flag (both through CLI and ant), and though report listeners. At least a couple of existing rules start providing autofixes (they can be imported from existing tools such as [the unofficial Eclipse Plugin](https://acanda.github.io/eclipse-pmd/)). The new flags and APIs are documented.

**Skill required/preferred:** Java


# Easy installation packages

There are various ways of packaging possible. PMD currently distributes a zip archive file, which contains PMD including all dependencies.

For many different operating systems, there are many packages. The goal would be, to produce an easier to install package, like a Debian .deb-archive, a Windows install executable, or provide recipies for [Chocolatey](https://chocolatey.org/), [Homebrew](http://brew.sh/), ...

Related bug tickets:
*   [#1195 Homebrew formula for `pmd` command line script](https://sourceforge.net/p/pmd/bugs/1195/)
*   [#1194 Chocolatey package for `pmd` command line script](https://sourceforge.net/p/pmd/bugs/1194/)
*   [#1193 Debian package for `pmd` command line script](https://sourceforge.net/p/pmd/bugs/1193/)

**Expected outcome:** Official packages and formulas are made available. Keeping them up to date and published is stream-lined in our Maven build process.

**Skills required/preferred:** Shell Scripting, Maven usage

# Add Support for TypeScript

See <https://sourceforge.net/p/pmd/bugs/1137/>

**Expected outcome:** CPD supports TypeScript and PMD supports TypeScript. A few basic rules have been created.

**Skills required/preferred:**

# Dead Code Detection

Stumbled across [DCD](https://github.com/pmd/pmd/blob/master/pmd-core/src/main/java/net/sourceforge/pmd/dcd/DCD.java) - maybe worth to put forward?

**Expected outcome:**

**Skills required/preferred:**


# Data Flow Analysis

TODO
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

**Expected outcome:**

**Skills required/preferred:**


# Clean Code Ruleset

Provide a preconfigured ruleset which has rules activated, that encourage clean code style. Identify missing rules.
TODO needs more detail...

**Expected outcome:**

**Skills required/preferred:**


# Low hanging fruits

TODO
maybe we find some (old) bugs…

**Expected outcome:**

**Skills required/preferred:**
