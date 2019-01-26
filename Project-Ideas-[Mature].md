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

As type resolution depends on a correctly set auxclasspath option, PMD should verify this, failing fast if not set at all, and providing proper warnings on missing classes.

Additionally, it would be interesting to explore changes to how type resolution is performed. Currently a full AST analysis is performed if any rule declares use of type resolution. However, such rules usually care for a small portion of the AST. Changing this full tree analysis to a subtree analysis on demand (with dynamic programming) could speed up execution time by reducing analysis scope.

Ideally, all the features of type resolution are exposed to XPath based rules as well.

#### Impact

Full Type Resolution greatly empowers PMD to perform far more complex and accurate analysis, while keeping the blazing speed it currently offers. This would allow to import rules form other tools allowing users to reduce their toolsets while maximizing customization and performance.

#### Expected outcome

All appropriate nodes of the AST can know their produced types. At least one new rule is produced to shows this working. A proper performance analysis has been performed to consider on-demand type resolution. The code is documented.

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

For many different operating systems, there are many packages. The goal would be, to produce an easier to install package, like a Debian .deb-archive, a Windows install executable (e.g. via [nullsoft scriptable install system](http://nsis.sourceforge.net), or provide recipies for [Chocolatey](https://chocolatey.org/), [Homebrew](http://brew.sh/), [Fink](http://finkproject.org), [Snappy](https://snapcraft.io/)...

Related (old) feature requests:
*   [#1195 Homebrew formula for `pmd` command line script](https://sourceforge.net/p/pmd/bugs/1195/)
*   <strike>[#1194 Chocolatey package for `pmd` command line script](https://sourceforge.net/p/pmd/bugs/1194/)</strike> Chocolatey already provides a package: https://chocolatey.org/packages/pmd | https://github.com/AnthonyMastrean/chocolateypackages/tree/master/packages/pmd
*   [#1193 Debian package for `pmd` command line script](https://sourceforge.net/p/pmd/bugs/1193/)

#### Impact

Easier access by developers to PMD. Keeping up to date with latest versions is further simplified even when not using Maven / Gradle.

#### Expected outcome

Official packages and formulas are made available for at least one system.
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

Continuation of the project from GSoC 2018

* auxclasspath support ([Support auxclasspath / typeresolution](https://github.com/pmd/pmd-regression-tester/issues/48))
* support other languages

#### Rationale
#### Impact
#### Expected outcome
#### Desirable skills
#### What the student will learn
#### Proposed mentors


# Ruleset Builder / Configuration Editor

:construction:

See also: https://github.com/pmd/pmd/wiki/Project-Ideas-%5BInception%5D#ui---ruleset-builder

#### Rationale
#### Impact
#### Expected outcome
#### Desirable skills
#### What the student will learn
#### Proposed mentors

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
