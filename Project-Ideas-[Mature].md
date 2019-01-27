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
1. [Complete type resolution for Java](#complete-type-resolution-for-java)
1. [Easy installation packages](#easy-installation-packages)
1. [Enhanced PMD Regression Tester](#enhanced-pmd-regression-tester)
1. [Ruleset Builder / Configuration Editor](#ruleset-builder---configuration-editor)
1. [Ruleset Schema Migration Tool](#ruleset-schema-migration-tool)
1. [New Rules](#new-rules)
1. [Reworking DFA](#reworking-dfa)

# Complete type resolution for Java

#### Rationale

For some time PMD has supported Type Resolution, being able to detect the type associated with different nodes in the AST, however, such support for Java is only partial.

The goal of this project is to fully implement Type Resolution for all nodes with associated types, and write rules demonstrating such support (for instance, implementing rules equivalent to FindBugs' [GC_UNRELATED_TYPES](http://findbugs.sourceforge.net/bugDescriptions.html#GC_UNRELATED_TYPES)).

The rule [UnusedPrivateMethod](https://pmd.github.io/latest/pmd_rules_java_bestpractices.html#unusedprivatemethod) currently suffers from one limitation in type resolution: The return type of method calls is not determined leading to false positives as described
in [issue #1531](https://github.com/pmd/pmd/issues/1531).

As type resolution depends on a correctly set auxclasspath option, PMD should verify this, failing fast if not set at all, and providing proper warnings on missing classes.

Additionally, it would be interesting to explore changes to how type resolution is performed. Currently a full AST analysis is performed if any rule declares use of type resolution. However, such rules usually care for a small portion of the AST. Changing this full tree analysis to a subtree analysis on demand (with dynamic programming) could speed up execution time by reducing analysis scope.

Ideally, all the features of type resolution are exposed to XPath based rules as well.

#### Impact

Full Type Resolution greatly empowers PMD to perform far more complex and accurate analysis, while keeping the blazing speed it currently offers. This would allow to import rules from other tools allowing users to reduce their toolsets while maximizing customization and performance.

#### Expected outcome

All appropriate nodes of the AST can know their produced types. At least one new rule is produced to show this working. A proper performance analysis has been performed to consider on-demand type resolution. The code is documented.

#### Desirable skills

Intermediate Java, Understanding compiler construction

#### What the student will learn

Detailed knowledge of Java's type system and resolution rules. Dealing with the Java Language Specification. Profiling and performance tuning in Java.

#### Proposed mentors

* [Juan Martin Sotuyo Dodero](https://github.com/jsotuyod)
* [Andreas Dangel](https://github.com/adangel)



# Easy installation packages

#### Rationale

There are various ways of packaging possible. PMD currently distributes a zip archive file, which contains PMD including all dependencies.

For many different operating systems, there are many packages. The goal would be, to produce an easier to install package, like a Debian .deb-archive, a Windows install executable (e.g. via [nullsoft scriptable install system](http://nsis.sourceforge.net)), or provide recipes for [Chocolatey](https://chocolatey.org/), [Homebrew](http://brew.sh/), [Fink](http://finkproject.org), [Snappy](https://snapcraft.io/).

Additionally, not every user needs all languages. So, there could be tailored packages, that only include a few languages. One arrangement could be to have a package that only includes languages, that have full PMD support (all languages, that have rules and can analyze source code) additionally to a package, that includes all languages (CPD + PMD).

Related (old) feature requests:
*   [#1195 Homebrew formula for `pmd` command line script](https://sourceforge.net/p/pmd/bugs/1195/)
*   <strike>[#1194 Chocolatey package for `pmd` command line script](https://sourceforge.net/p/pmd/bugs/1194/)</strike> Chocolatey already provides a package: https://chocolatey.org/packages/pmd | https://github.com/AnthonyMastrean/chocolateypackages/tree/master/packages/pmd
*   [#1193 Debian package for `pmd` command line script](https://sourceforge.net/p/pmd/bugs/1193/)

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

* [Andreas Dangel](https://github.com/adangel)


# Enhanced PMD Regression Tester

:construction:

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

* [Juan Martin Sotuyo Dodero](https://github.com/jsotuyod)
* [Andreas Dangel](https://github.com/adangel)


# Ruleset Builder / Configuration Editor

:construction:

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

#### Impact

Easier usage of PMD as it is intended to be used: With custom rulesets.
It lowers the barrier to start using PMD.

#### Expected outcome

A GUI tool that is either standalone or integrated into the Rule Designer.
The tools allows to browse built-in rules (the rules that are shipped with PMD itself).
The selected rules can be saved in a new ruleset file, that can be instantly used
to run PMD.

A stretch goal would be to support custom rules as well. This will require
some additional configuration and classloading.

#### Desirable skills

Java, Basic JavaFX, XML

#### What the student will learn

JavaFX GUI Design, Integration of an existing Java tool (in this case PMD) via its API

#### Proposed mentors

*   [Andreas Dangel](https://github.com/adangel)
*   [Clément Fournier](https://github.com/oowekyala)


# Ruleset Schema Migration Tool

:construction:

#### Rationale
#### Impact
#### Expected outcome
#### Desirable skills
#### What the student will learn
#### Proposed mentors

# New Rules

:construction:

E.g.
* [[java] New rules around Optional usage for Java 8+](https://github.com/pmd/pmd/issues/1034)
* https://github.com/pmd/pmd/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+label%3Aa%3Anew-rule

#### Rationale
#### Impact
#### Expected outcome
#### Desirable skills
#### What the student will learn
#### Proposed mentors

# Reworking DFA

:construction:

See also https://github.com/pmd/pmd/wiki/Project-Ideas-%5BInception%5D#data-flow-analysis-and-control-flow-graph

#### Rationale
#### Impact
#### Expected outcome
#### Desirable skills
#### What the student will learn
#### Proposed mentors
