This document provides brief descriptions of candidate projects for undergrad students through programs such as Google Summer of Code, or ITBA's final project.

The objective is to define clearly the objective, identified tasks to perform, and expected output.

**Please note:** This page shows ideas that have matured enough and are ready to be taken on. Inception stage ideas can be found [here](https://github.com/pmd/pmd/wiki/Project-Ideas-%5BInception%5D)

Helpful info:

![Google Summer of Code Logo](https://developers.google.com/open-source/gsoc/resources/downloads/GSoC-logo-horizontal-200.png)
* [GSoC Student Manual](http://write.flossmanuals.net/gsocstudentguide/)
* [GSoC Mentor Manual](http://write.flossmanuals.net/gsoc-mentoring/)
* [GSoC Timeline](https://developers.google.com/open-source/gsoc/timeline)
    * April 3 16:00 UTC: All proposals must be submitted
    * April 3 - 16: Review all submitted student proposals
    * April 17, 16:00 UTC: Deadline to submit slot requests
    * May 4, 2017: Student Projects Announced

**Current Status (2017-03-22) of applications / interested students:**

_Please note, that we expect to have only limited seats available for GSoC. We have only two mentors, which limits the students, we can accept for the GSoC program also to at most two students._

<table><tr><th>Project</th><th>Student</th><th>Possible Mentors</th><th>GSoC Proposal</th></tr>
<tr><td><a href="#complete-type-resolution-for-java">Complete type resolution for Java</a></td><td>Bendegúz Nagy</td><td>Juan Martin Sotuyo Dodero, Andreas Dangel</td><td></td></tr>
<tr><td><a href="#metrics-framework">Metrics Framework</a></td><td>Clément Fournier</td><td>Andreas Dangel</td><td>Draft</td></tr>
<tr><td><a href="#full-antlr-support">Full Antlr Support</a></td><td>Saurabh Anand</td><td>Juan Martin Sotuyo Dodero, Andreas Dangel</td><td></td></tr>
<tr><td>Clean Code Rules</td><td><a href="https://github.com/pmd/pmd/issues/298">YaroslavTER</a></td><td></td><td></td></tr>
<tr><td>Easy Installation Packages or Autofixable code</td><td><a href="https://github.com/pmd/pmd/issues/302">Bhargav Thanki</td><td></td><td></td></tr>
<tr><td>High-level analysis of an Object Oriented system architecture</td><td><a href="https://github.com/pmd/pmd/issues/301">Dmytro Dashenkov</td><td></td><td></td></tr>
<tr><td>Auto Fixable Issues or the Metrics Framework</td><td><a href="https://github.com/pmd/pmd/issues/304">Jose</td><td></td><td></td></tr>
</table>


#### Table of Contents:
1. [Full Antlr Support](#full-antlr-support)
1. [Auto fixable issues](#auto-fixable-issues)  
1. [Complete type resolution for Java](#complete-type-resolution-for-java) 
1. [Metrics Framework](#metrics-framework) 
1. [Easy installation packages](#easy-installation-packages) 

# Full Antlr Support

#### Rationale

PMD currently supports languages with grammars built on JavaCC, by providing base AST node classes, and bridging the XPath capabilities of Saxon to the AST.

The purpose of this project is to provide equivalent support for grammars built with Antlr 4. We expect developers to be able to write rules either as AST visitors or XPath expressions with minimum differences to what they currently do for JavaCC. This would allow to fully support languages that are currently only supported for CPD.

#### Impact

This opens the door for PMD to fully support dozens of new languages. This is huge to enlarge our community, and provide an homogeneous toolset for full stack developers.

#### Expected deliverables

PMD supports one additional language using an [Antlr based grammar](https://github.com/antlr/grammars-v4) with a few rules as proof of concept.

At least 1 rule is written using an XPath expression, and at least 1 rule is written as an AST visitor in Java.

Swift would be a good candidate, but others would work too.

#### Desirable skills

Intermediate Java, Understanding compiler construction

#### What the student will learn

Better understanding of AST construction. Deep knowledge of XPath. Getting to understand the building blocks for development languages and their caveats. Static code analysis basics.

#### Proposed mentors

* [Juan Martin Sotuyo Dodero](https://github.com/jsotuyod)
* [Andreas Dangel](https://github.com/adangel)

#### Possible Student

* Saurabh Anand

# Auto fixable issues

#### Rationale

PMD is currently able to traverse the AST to detect issues. Upon doing so, it knows which tokens are involved in the violation, along with the file, lines and columns involved.

The goal of this project is to model fixes for violations, in such way that rules may not only detect violations, but could optionally provide fixes for them.

It would also be needed to implement fixes on a number of existing rules. We could take such fixes from some of the current plugins to bind PMD into some IDEs that already provide them on their own.

These fixes could be exposed on a number of ways:

1.  Through an API, so that IDE integrations can use them.
2.  Through reports, so that tools such as Arcanist can use them.
3.  Directly applied onto the files, when PMD is run with a proper flag.

#### Impact

The cost of adoption by new users is greatly lowered, by allowing to quickly fixing violations even on legacy projects. Reduces the burden of keeping code in shape by automating even further the process.

#### Expected outcome

PMD is capable of providing fixes for violations through reports, applied directly into the codebase through a new flag (both through CLI and ant), and though report listeners. At least a couple of existing rules start providing autofixes (they can be imported from existing tools such as [the unofficial Eclipse Plugin](https://acanda.github.io/eclipse-pmd/)). The new flags and APIs are documented. The Eclipse plugin exposes these fixes as quick fixes.

#### Desirable skills

Intermediate Java

#### What the student will learn

Deep understanding of the AST representation of source code.

#### Proposed mentors

* [Juan Martin Sotuyo Dodero](https://github.com/jsotuyod)

# Complete type resolution for Java

#### Rationale

For some time PMD has supported Type Resolution, being able to detect the type associated with different nodes in the AST, however, such support for Java is only partial.

The goal of this project is to fully implement Type Resolution for all nodes with associated types, and write rules demonstrating such support (for instance, implementing rules equivalent to FindBugs' [GC_UNRELATED_TYPES](http://findbugs.sourceforge.net/bugDescriptions.html#GC_UNRELATED_TYPES)).

There are some type resolution specific rules (see [typeresolution ruleset](https://pmd.github.io/pmd-5.5.3/pmd-java/rules/index.html#Type_Resolution)). Merge these back into the standard rules. In general, a Rule should use Type Resolution when it can, and fall back on non-TypeResolution approach otherwise. No need for separate Rules for TypeResolution/non-TypeResolution.

As type resolution depends on a correctly set auxclasspath option, PMD should verify this, failing fast if not set at all, and providing proper warnings on missing classes.

Additionally, it would be interesting to explore changes to how type resolution is performed. Currently a full AST analysis is performed if any rule declares use of type resolution. However, such rules usually care for a small portion of the AST. Changing this full tree analysis to a subtree analysis on demand (with dynamic programming) could speed up execution time by reducing analysis scope.

Ideally, all the features of type resolution are exposed to XPath based rules as well.

#### Impact

Full Type Resolution greatly empowers PMD to perform far more complex and accurate analysis, while keeping the blazing speed it currently offers. This would allow to import rules form other tools allowing users to reduce their toolsets while maximizing customization and performance.

#### Expected outcome

All appropriate nodes of the AST can know their produced types. At least one new rule is produced to shows this working. A proper performance analysis has been performed to consider on-demand type resolution.

#### Desirable skills

Intermediate Java, Understanding compiler construction

#### What the student will learn

Detailed knowledge of Java's type system and resolution rules. Dealing with the Java Language Specification. Profiling and performance tuning in Java.

#### Proposed mentors

* [Juan Martin Sotuyo Dodero](https://github.com/jsotuyod)
* [Andreas Dangel](https://github.com/adangel)

#### Possible Student

* Bendegúz Nagy

# Metrics Framework

#### Rationale

PMD currently has a code size ruleset for Java, and a couple extra rules such as `GodClassRule` that detect violations based on metrics. However, this is implemented by the rules themselves in isolation.

The goal would be to provide metrics framework directly into the core to gather metrics on compilation units that can be freely accessible by rules. Extra metrics and rules may be added.

The metric gathering should probably work like Data Flow Analysis and type resolution, on a first stage before rules are applied, and only if any active rules needs it.

The metrics are from the book *"Object-Oriented Metrics in Practice"* (Lanza; Marinescu). There are in total 24 different metrics. As a proof of concept the `GodClassRule` should be refactored to use the new metrics framework and one more rule should be implemented, e.g. to detect Feature Envy methods.

#### Impact

A whole family of rules can be implemented, while reusing metrics computation to keep performance.

#### Expected outcomes

`GodClassRule` uses the new metrics framework; other rules, that benefit from the framework, have been identified. The metrics framework is documented.

#### Desirable skills

Intermediate Java

#### What the student will learn

Better understanding of code metrics available in Object Oriented Programming and their use.

#### Proposed mentors

* [Andreas Dangel](https://github.com/adangel)

#### Possible Student

* Clément Fournier


# Easy installation packages

#### Rationale

There are various ways of packaging possible. PMD currently distributes a zip archive file, which contains PMD including all dependencies.

For many different operating systems, there are many packages. The goal would be, to produce an easier to install package, like a Debian .deb-archive, a Windows install executable, or provide recipies for [Chocolatey](https://chocolatey.org/), [Homebrew](http://brew.sh/), ...

Related bug tickets:
*   [#1195 Homebrew formula for `pmd` command line script](https://sourceforge.net/p/pmd/bugs/1195/)
*   [#1194 Chocolatey package for `pmd` command line script](https://sourceforge.net/p/pmd/bugs/1194/)
*   [#1193 Debian package for `pmd` command line script](https://sourceforge.net/p/pmd/bugs/1193/)

#### Impact

Easier access by developers to PMD. Keeping up to date with latest versions is further simplified even when not using Maven / Gradle.

#### Expected outcome

Official packages and formulas are made available, at the very least for Homebrew, Chocolatey and Debian-based Linux. Keeping them up to date and published is stream-lined in our Maven build process. The deb package is hosted at launchpad for at least debian and ubuntu.

#### Desirable skills

Basic Shell Scripting, Intermediate Maven usage

#### What the student will learn

Package management, build automation.

#### Proposed mentors

* [Andreas Dangel](https://github.com/adangel)
