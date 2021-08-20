This document provides brief descriptions of candidate projects for undergrad students through programs such as Google Summer of Code, or ITBA's final project.

The objective is to define clearly the objective, identified tasks to perform, and expected output.

**Please note:** This page shows ideas that have matured enough and are ready to be taken on. Inception stage ideas can be found at [Project Ideas [Inception]](https://github.com/pmd/pmd/wiki/Project-Ideas-%5BInception%5D) and on the more general [[Roadmap page|Roadmap-and-future-directions]].

Older ideas, already taken can be found at [[Taken Ideas Archive & Status|Taken-Ideas-Archive]].

**Helpful info:**

![Google Summer of Code Logo](https://developers.google.com/open-source/gsoc/resources/downloads/GSoC-logo-horizontal-200.png)
* [[General PMD GSoC Page|Google-Summer-of-Code]]
* [[Newcomers' Guide|Newcomers'-Guide]]
* [GSoC Student Manual](http://write.flossmanuals.net/gsocstudentguide/)
* [GSoC Mentor Manual](http://write.flossmanuals.net/gsoc-mentoring/)
* [GSoC Timeline](https://developers.google.com/open-source/gsoc/timeline) 2019
    * April 9 18:00 UTC: All proposals must be submitted
    * May 6 18:00 UTC: Student Projects Announced
    * May 27: Coding starts
    * June 28 18:00 UTC: Phase 1 Evaluation deadline
    * July 26 18:00 UTC: Phase 2 Evaluation deadline
    * August 19 - 26 18:00 UTC: Final week

**Current Status:**

We are in the process of maturing the idea list, this is a draft from carry over ideas from previous years.

_Please note, that we expect to have only limited seats available for GSoC. We have only two mentors, which limits the students, we can accept for the GSoC program also to at most two students._



#### Table of Contents:
1. [Easy installation packages](#easy-installation-packages)
1. [Enhanced PMD Regression Tester](#enhanced-pmd-regression-tester)
1. [Ruleset Builder / Configuration Editor](#ruleset-builder---configuration-editor)
1. [Ruleset Schema Migration Tool](#ruleset-schema-migration-tool)
1. [New Rules](#new-rules)
1. [Data Flow Analysis and Control Flow Graph](#data-flow-analysis-and-control-flow-graph)


# Easy installation packages

#### Rationale

There are various ways of packaging possible. PMD currently distributes a zip archive file, which contains PMD
including all dependencies and all languages.

For many different operating systems, there are many packages. The goal would be, to produce an easier to
install package, like a Debian .deb-archive, a Windows install executable
(e.g. via [nullsoft scriptable install system](http://nsis.sourceforge.net)), or provide recipes for
[Chocolatey](https://chocolatey.org/), [Homebrew](http://brew.sh/), [Fink](http://finkproject.org),
[Snappy](https://snapcraft.io/).

**SDKman**

Alternatively or additionally, we could distribute PMD via [SDKman](https://sdkman.io/). Using SDKman has these
advantages/disadvantages:
* + convenient
* + cross-platform
* + some developers may already be using it
* + no long review to get into approved repos (eg ubuntu)
* + open source
* + supports keeping several parallel versions
* - not OS-native (eg .deb)
* - less easy for true newbies
* - no incremental updates

**pmd packager tool**

Another way to approach this, is to provide a own "pmd packager tool". Not every user needs all languages.
So, there could be tailored packages, that only include a few languages. One arrangement could be to
have a package that only includes languages, that have full PMD support (all languages, that have rules
and can analyze source code) additionally to a package, that includes all languages (CPD + PMD).

* Biggest modules: Apex, Scala
* Example CLI:

```
pmdp add-module apex
pmdp add-module "https://pmd-contributions.org/languages/php"
pmdp update
```


Related (old) feature requests:
*   <strike>[#1195 Homebrew formula for `pmd` command line script](https://sourceforge.net/p/pmd/bugs/1195/)</strike> see existing packages
*   <strike>[#1194 Chocolatey package for `pmd` command line script](https://sourceforge.net/p/pmd/bugs/1194/)</strike> see existing packages
*   [#1193 Debian package for `pmd` command line script](https://sourceforge.net/p/pmd/bugs/1193/)

Existing packages:
*   NPM: https://libraries.io/npm/pmd-bin, https://www.npmjs.com/package/pmd-bin
*   Homebrew: https://libraries.io/homebrew/pmd, https://formulae.brew.sh/formula/pmd
*   Chocolatey: https://chocolatey.org/packages/pmd

#### Impact

Easier access by users to PMD. Keeping up to date with latest versions is further simplified even when not using Maven / Gradle.

#### Expected outcome

Official packages and formulas are made available for at least one (additional) system.
Keeping them up to date and published is stream-lined in our Maven build process.
The deb package would be hosted at launchpad for at least debian and ubuntu, other packages could be hosted
for download at our sourceforge space or at bintray.

#### Desirable skills

Basic Shell Scripting, Intermediate Maven usage, Multi-OS

#### What the student will learn

Package management, build automation.

#### Proposed mentors

*   [Andreas Dangel](https://github.com/adangel)


# Enhanced PMD Regression Tester

#### Rationale

With the GSoC project from 2018 we got a new great tool, that we have integrated
in our development process: Each pull request runs the PMD with the changes applied
against a few other open source projects. The results are then compared with a baseline
created from the master branch to identify new rule violations and potential processing
errors. The result is then added as a comment to the pull request.
This tool is the [PMD Regression Tester](https://github.com/pmd/pmd-regression-tester)
and is a great help in improving detection quality of PMD avoiding false positives and
false negatives.

The tool currently lacks two important features:

* In order to improve accuracy of the report for Java, type resolution needs to be
integrated. This means that the analyzed open source project needs to be compiled first
(or pre-compiled binaries need to be fetched additionally to the source code) to that
PMD can be executed with the correct auxclasspath. See [Issue #48: Support auxclasspath / typeresolution](https://github.com/pmd/pmd-regression-tester/issues/48).

* Other languages like Apex or PLSQL are not supported.


#### Impact

More stable releases, higher confidence, improved insight in how much better the
analysis results are by looking at report diffs.

#### Expected outcome

The PMD regression tester has been enhanced in a generic way to be able to
execute PMD with the correct auxclasspath. The configuration for at least one
of the projects we analyze has been adjusted to use this new way.

At least one additional open source project in a language other than Java has
been added to the configuration to be analyzed.

We have automated tests, that make us aware, if the regression tool doesn't work
anymore as expected.

#### Desirable skills

Basic Ruby, Basic Shell Scripting

#### What the student will learn

Build automation, programming skills.

#### Proposed mentors

*   [Juan Martin Sotuyo Dodero](https://github.com/jsotuyod)
*   [Andreas Dangel](https://github.com/adangel)


# Ruleset Builder / Configuration Editor

#### Rationale

The recommended way of using PMD is to create own, custom rulesets, see
[Best Practices](https://pmd.github.io/latest/pmd_userdocs_best_practices.html).
However, currently you need to lookup the rule index manually, e.g. for
[Java](https://pmd.github.io/latest/pmd_rules_java.html) and write up the
ruleset XML file in a text editor manually.

With a GUI tool, it would become much simpler to create a custom ruleset:
Browsing the available rules, reading the description and examples, picking
the rule and setting the rule properties as needed.

The [PMD Eclipse Plugin](https://github.com/pmd/pmd-eclipse-plugin) has some
UI, that comes close to such a UI tool (see Workspace Preferences - Global Rule
Management), but it is not very intuitive to use.
This can be used as inspiration.

The ruleset builder can also help in validating and migrating old rulesets,
e.g. migrating from PMD 5.x to PMD 6, where we moved the rules into categories.

Related work / features:

* https://libraries.io/npm/sort-pmd-rules


#### Impact

Easier usage of PMD as it is intended to be used: With custom rulesets.
It lowers the barrier to start using PMD.

#### Expected outcome

A GUI tool that is a standalone web application.
The tool allows to browse built-in rules (the rules that are shipped with PMD itself).
The selected rules can be saved in a new ruleset file, that can be instantly used
to run PMD. The selected rules can also be configured via the properties.

A stretch goal would be to support custom rules as well. This will require
some additional configuration and potentially classloading.

There is one additional challenge to think about: With PMD 7 we are
planning to rework the ruleset schema, see [[Schema Version 7.0.0|Schema-version-7.0.0]]. The solution should therefore design a
data model, that is independent of the actual schema that is used.

#### Desirable skills

XML, JavaScript, maybe Java (depending on the web framework).

#### What the student will learn

GUI Design, Web application

#### Proposed mentors

*   [Andreas Dangel](https://github.com/adangel)
*   [Clément Fournier](https://github.com/oowekyala)


# Ruleset Schema Migration Tool

#### Rationale

For major versions of PMD, we might make changes to the ruleset schema, that are
not entirely backwards compatible. In order to make it easier to use the new PMD
version with an old ruleset, a migration tool can be useful.

There is already a migration tool for converting pre-6 rulesets to 6.x rulesets:
https://github.com/asarkar/pmd-migration-tool

The changes from pre-6 to 6 were mostly reorganizing the rules from rulesets into
categories. The changes from 6 to 7 will be a bit more drastic, see
[[Schema Version 7.0.0|Schema-version-7.0.0]]. While the changes are more drastic,
the conversion probably can be solved through "simple" transformations.

The tool could be later on integrated into a Ruleset Configuration Editor, see [the project above](#ruleset-builder---configuration-editor), allowing to load/import
an "old" ruleset.


#### Impact

Faster adoption of new PMD versions. Simplified code in PMD, since it only needs
to deal with one version and there is no compatibility layer included.

#### Expected outcome

A tool (not necessarily command line), that takes an existing ruleset as input and recreates the
same ruleset in the new format. Any problems like missing rules, etc. should
be reported.

Additionally a library, that can be used by the Ruleset Configuration Editor
for reading old rulesets.

#### Desirable skills

XML, maybe XSLT

#### What the student will learn

Data transformation, integration of different tools, compatibility

#### Proposed mentors

*   [Juan Martin Sotuyo Dodero](https://github.com/jsotuyod)
*   [Clément Fournier](https://github.com/oowekyala)


# New Rules

#### Rationale

PMD ships with a lot of rules for Java already, but there is one category
that needs improvement: Security.

The project will be, to implement new rules to find security flaws in Java
applications. Well known security problems can be seen at [OWASP](https://www.owasp.org/) - the Open Web Application Security Project.
They provide the [Top 10 List](https://www.owasp.org/index.php/Category:OWASP_Top_Ten_Project) of web
application security risks (e.g. SQL injection).
Based on this list, new rules can be selected. OWASP also provides a lot of
test cases in their [Benchmark Project](https://www.owasp.org/index.php/Benchmark).

There is another project, that started this effort: https://github.com/GDSSecurity/GDS-PMD-Security-Rules This is however based
on an old version of PMD.

And there is an updated version of the same here: https://github.com/albfernandez/GDS-PMD-Security-Rules

Unfortunately the license is not completely clear: It's either [GPL-2.0](https://opensource.org/licenses/GPL-2.0) or [RPL-1.5](https://opensource.org/licenses/RPL-1.5).

General ideas for security rules are e.g (in)correct usage of the java cryptography APIs (like hard-coded passwords, usage of weak algorithms, ...).

Other rule ideas are already tracked in our issue tracker:
https://github.com/pmd/pmd/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+label%3Aa%3Anew-rule

Rules, that were not referenced by any ruleset (and thus have not been used), have been removed with PMD 7.
The reason is, that these rules were not fully implemented and had no tests. But here is a list of the rules,
in case they seem useful - in this case, we might think about reimplementing them:

*   [GenericLiteralCheckerRule](https://github.com/pmd/pmd/blob/86cc64f3e025f6451901e13e232ba89c03a60018/pmd-java/src/main/java/net/sourceforge/pmd/lang/java/rule/GenericLiteralCheckerRule.java): rule that matches a (string) literal
    against a configurable regex. Could be used to implement AvoidUsingHardCodedIP.
*   [StringConcatenationRule](https://github.com/pmd/pmd/blob/86cc64f3e025f6451901e13e232ba89c03a60018/pmd-java/src/main/java/net/sourceforge/pmd/lang/java/rule/StringConcatenationRule.java): Not sure, maybe it was intended to look
    for patterns like `"a" + "b" + "c" + "d"` in combination with (for) loops.
*   [UselessAssignment](https://github.com/pmd/pmd/blob/86cc64f3e025f6451901e13e232ba89c03a60018/pmd-java/src/main/java/net/sourceforge/pmd/lang/java/rule/UselessAssignment.java): It's a dataflow based rule. Detects, if a variable is
    assigned, but not used - e.g. because another value is assigned. It seems to be the same, what the rule
    DataflowAnomalyAnalysis can detect: DD (definition definition) and DU (definition undefinition).
*   [GenericClassCounterRule](https://github.com/pmd/pmd/blob/86cc64f3e025f6451901e13e232ba89c03a60018/pmd-java/src/main/java/net/sourceforge/pmd/lang/java/rule/design/GenericClassCounterRule.java):
    A generic rule that can be configured to "count" classes of certain type
    based on either their name (full name, prefix, suffixes anything can be
    matched with a regex), and/or their type.
*   [PositionalIteratorRule](https://github.com/pmd/pmd/blob/86cc64f3e025f6451901e13e232ba89c03a60018/pmd-java/src/main/java/net/sourceforge/pmd/lang/java/rule/design/PositionalIteratorRule.java):
    Finds while-loops that loop over a iterator and advance the iterator via `next`
    more than once: e.g. `while (it.hasNext()) { Object o1 = it.next(); Object o2 = it.next(); }`.
*   [CodeInCommentsRule](https://github.com/pmd/pmd/blob/master/pmd-java/src/main/java/net/sourceforge/pmd/lang/java/rule/documentation/CodeInCommentsRule.java):
    That could be implemented by some regexes, that are applied against any comments.
    The regex could look for assignments (`.*=.*`) and method calls (`.*\(.*\)`).
*   [HeaderCommentsRule](https://github.com/pmd/pmd/blob/master/pmd-java/src/main/java/net/sourceforge/pmd/lang/java/rule/documentation/HeaderCommentsRule.java):
    Restrictions regarding the legal placement and content of the file header. Could be used to verify/enforce
    a common license header.

Other ideas:

*   Enum rule: Rule to enforce trailing comma for enum constants. Possible with PMD 7.0.0.
*   Cognitive Complexity rule, see also [#2162 [apex] Cognitive Complexity rule](https://github.com/pmd/pmd/issues/2162)
    and [#2329 [java] Cognitive Complexity Rule for java](https://github.com/pmd/pmd/issues/2329).
*   Java 14 specific rules:
    *   Use a switch expression instead of a switch statement
    *   Use multiple case labels instead of fall-through


#### Impact

PMD can be used to identify security issues.

#### Expected outcome

New rules including unit tests. If necessary, improvements to PMD itself,
in order to implement the rules.

#### Desirable skills

Java, XPath

#### What the student will learn

Analyzing source code, understanding security issues

#### Proposed mentors

*   [Andreas Dangel](https://github.com/adangel)
*   [Juan Martin Sotuyo Dodero](https://github.com/jsotuyod)


# Data Flow Analysis and Control Flow Graph

#### Rationale

[Data-flow analysis](https://en.wikipedia.org/wiki/Data-flow_analysis) (DFA) is a useful technique to reason about the static structure of a program. In compilers, it's essential to emit code and optimise it. In static analysis tools like PMD, they can be used to e.g.
* Spot useless assignments:
```java
int a = 2; // the value "2" is useless, it's replaced in every branch of the if.
if (..) {
    a = 3;
} else {
    a = 4;
}
```
* Spot common subexpressions:
```java
(a + b) - (a + b)/4 // (a+b) will never change value during the evaluation of the expression, it could be moved somewhere else
```
* Spot loop-invariant code, and suggest to move it outside the loop

PMD already has utilities to compute a data-flow graph on Java source. Those utilities are barely used in PMD, because they have several problems as of now:
* They're out of data with the Java features introduced after Java 1.5. That includes e.g. lambda expressions, try-with-resources, multicatch blocks, probably foreach loop as well
* The API is very confusing, unintuitive and under-documented
* They're very inefficient. The data-flow graph is computed greedily for the entire source file, even though rules may only want to know about a subset of it (and most rules don't even need it).

Open issues with the current implementation are tracked on the label [in:data-flow](https://github.com/pmd/pmd/issues?q=is%3Aopen+is%3Aissue+label%3Ain%3Adata-flow).

The [codebase](https://github.com/pmd/pmd/tree/master/pmd-java/src/main/java/net/sourceforge/pmd/lang/java/dfa) itself is heavily outdated as it was written pre Java 5. We've come to an understanding that they can be replaced entirely and redesigned from scratch. That will give the student **a lot of liberty** to make their own design decisions.


#### Impact

* A reliable DFA would allow new rules to be written, and to simplify some existing rules. Especially for security rules, knowing from where a data entity coming, is important to figure out, whether the usage is a security risk or not (keyword: tainting).
* A modern and maintainable implementation would allow us to improve on it incrementally as features are added to the Java language (e.g. switch expressions in Java 12).


#### Expected outcome

##### Goals

The student should design a subsystem that:
* Can compute the control-flow graph (CFG) of a block of code
  * This should be done on-demand, i.e. when a user asks for it.
* Exposes a simple and high-level API to access and query the CFG from rules

The student should at least refactor the rule DataflowAnomalyAnalysis to make use of that new framework. That rule is meant to report useless assignments.


##### Non-goals

To simplify the problem to solve, we state explicitly that the following are not expected to be tackled:
* We focus only on local CFA (i.e., within a single method). Interprocedural analysis is a non-goal.
* We focus only on the analysis of Java source code. Analysing other languages is a non-goal.


#### Desirable skills

Java

#### What the student will learn

API design in Java, compiler theory (CFA, DFA)

#### Proposed mentors

*   [Andreas Dangel](https://github.com/adangel)
*   [Clément Fournier](https://github.com/oowekyala)
*   [Juan Martin Sotuyo Dodero](https://github.com/jsotuyod)
