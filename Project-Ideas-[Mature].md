This document provides brief descriptions of candidate projects for undergrad students through programs such as Google Summer of Code, or ITBA's final project.

The objective is to define clearly the objective, identified tasks to perform, and expected output.

**Please note:** This page shows ideas that have matured enough and are ready to be taken on. Inception stage ideas can be found at [Project Ideas [Inception]](https://github.com/pmd/pmd/wiki/Project-Ideas-%5BInception%5D) and on the more general [Roadmap page](https://github.com/pmd/pmd/wiki/Roadmap-and-future-directions).

Older ideas, already taken can be found at [GSoC 2017 Taken Ideas Archive & Status](https://github.com/pmd/pmd/wiki/%5BGSoC-2017%5D-Taken-Ideas-Archive-and-Status).

**Helpful info:**

![Google Summer of Code Logo](https://developers.google.com/open-source/gsoc/resources/downloads/GSoC-logo-horizontal-200.png)
* [General PMD GSoC Page](https://github.com/pmd/pmd/wiki/%5BGSoC%5D-Google-Summer-of-Code)
* [Newcomers' Guide](https://github.com/pmd/pmd/wiki/Newcomers%27-Guide)
* [GSoC Student Manual](http://write.flossmanuals.net/gsocstudentguide/)
* [GSoC Mentor Manual](http://write.flossmanuals.net/gsoc-mentoring/)
* [GSoC Timeline](https://developers.google.com/open-source/gsoc/timeline) 2018
    * March 27 16:00 UTC: All proposals must be submitted
    * April 23 16:00 UTC: Student Projects Announced

**Current Status:**

We are in the process of maturing the idea list, this is a draft from carry over ideas from previous years.

_Please note, that we expect to have only limited seats available for GSoC. We have only two mentors, which limits the students, we can accept for the GSoC program also to at most two students._



#### Table of Contents:
1. [Complete type resolution for Java](#complete-type-resolution-for-java) 
1. [Easy installation packages](#easy-installation-packages) 
1. [Automated regression tests against real-world projects](#automated-regression-tests-against-real-world-projects)
1. [Support Java 10](#support-java-10)
1. [UI - New improved Designer](#ui---new-improved-designer)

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


# Automated regression tests against real-world projects

See also [#360](https://github.com/pmd/pmd/issues/360)

#### Rationale

As we work on PMD, we add new rules, update the language grammars to newer versions, and improve upon existing rules and analysis subsystems (Control Flow, Symbol Table, Type Resolution, etc.). We try to make our testing of these changes as extensive as possible, but we can come short of imagination, leading to defects after release; which at the very least are false positive / negatives, but can range all the way up to application crashes.

Being able to easily test against standard projects gives us a better insight into how our changes:

* Affect stability
* Affect performance
* Affect analysis accurancy

#### Impact

More stable releases, higher confidence, improved insight in how much better the analysis results are by looking at report diffs.

#### Expected outcome

A list of standard projects are defined (Spring Framework, Hibernate, Solr, etc.), and a specific version is cloned into a Travis build job, analyzed, and the results are compared against a baseline for the last published snapshot.

Failures during analysis fail the build. Analysis diffs are commented back to the Pull Request (using [Danger](https://github.com/danger/danger) or similar) for the reviewer's information.

Once the PR is merged, a new snapshot is uploaded, and a new baseline is stored.

The analysis is automated via a travis job, that is automatically executed for each push to the repository and each pull request. It should also be possible to run the same analysis locally and a vendor lock-in into travis should be avoided.

#### Desirable skills

Basic Shell Scripting, Basic Ruby

#### What the student will learn

Build automation, programming skills.

#### Proposed mentors

* [Juan Martin Sotuyo Dodero](https://github.com/jsotuyod)
* [Andreas Dangel](https://github.com/adangel)

# Support Java 10

**Implement Java 10's Local-Variable Type Inference**


#### Rationale

PMD's best supported language is Java. In order to keep this, we want to support the new upcoming Java 10 feature
of Local-Variable Type Inference. This new feature will be shipped with Java 10 (general availability is March 2018).
This project will also improve type resolution, since currently, the types of variable are taken from the
variable declaration till now.

The local-variable inference looks like this:

```
var list = new ArrayList<String>();  // infers ArrayList<String>
var stream = list.stream();          // infers Stream<String>
```


#### Impact

Supporting this new language feature and keeping up-to-date with the Java development helps PMD staying relevant.

#### Expected Outcome

PMD is able to parse new Java 10 source code. The correct type resolution of such local variable is demonstrated in unit and integration tests. Existing rules have been analyzed and adjusted, if they are impacted.

#### Desirable Skills

Java, Understanding compiler construction

#### What the student will learn

Using a fresh Java 10 feature, Dealing with Java Language Specification

#### Proposed Mentors

*   [Andreas Dangel](https://github.com/adangel)

#### Stretch goal(s)

*    Reviewing the current grammar and comparing it with the Java Language Specification. We currently have some certain differences in the AST structure, that is generated by our grammar, which we should fix step by step.
*    Have a look at [Java 11](http://openjdk.java.net/projects/jdk/11/). It might include [JEP 323](http://openjdk.java.net/jeps/323) which combines the new local variable syntax with lambdas.

#### References

*    This project is also in our issue tracker: See [#743](https://github.com/pmd/pmd/issues/743)
*    [JEP 286: Local-Variable Type Inference](http://openjdk.java.net/jeps/286)
*    [Java 10 downloads](http://jdk.java.net/10/) (pre-releases), [Java 10 project](http://openjdk.java.net/projects/jdk/10/)

# UI - New improved Designer

#### Rationale

The Designer is a UI developer tool, that helps in writing new PMD rules or examine existing rules. It supports all the languages PMD supports and displays the source as an abstract syntax tree (AST). You can write XPath expressions that are executed directly against the AST in order to develop new XPath based rules.

With PMD 6, we have now a JavaFX based Designer which provides a modern base for further enhancements.
The issue [#714](https://github.com/pmd/pmd/issues/714) lists already a couple of improvements.

#### Impact

The Designer is essential in gaining new contributions and rules. It is an important tool during the complete
process of developing new rules and bugfixing existing rules. Since the Designer is language agnostic, it the one
tool that can be used for all languages PMD supports.

#### Expected Outcome

An easy to use Designer GUI application. A documentation (updated documentation) on how to use it, like an example guide of creating a new rule with the help of the designer.

#### Desirable Skills

Java, JavaFX, XPath, Interest in getting to now additional languages (Apex, PLSQL, JavaScript, ...)

#### What the student will learn

JavaFX GUI design, Integration of an existing Java tool (in this case PMD) via its API

#### Proposed Mentors

*   [Andreas Dangel](https://github.com/adangel)
*   [Clément Fournier](https://github.com/oowekyala)
