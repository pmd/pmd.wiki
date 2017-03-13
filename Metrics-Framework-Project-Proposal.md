# Metrics Framework Project Proposal (GSoC 2017)

This proposal is [Clément Fournier](https://www.github.com/Oowekyala)'s proposal, based on [this project idea](Project-Ideas-[Mature].md#metrics-framework). 

## Rationale

**OO metrics** synthesize characteristics of OO entities (classes, methods) and of their relations, and if combined efficiently, can reveal to the programmer some of the *design antipatterns* that are specific to OO-systems. Their inherent comparability (they're numbers) means that they can be used to form simple and easily understandable detection rules. 

PMD's Java module already includes the `GodClassRule` which uses OO metrics to detect God Classes. However, two main problems impede the development of other metrics-based antipattern detection strategies in PMD:

* PMD's rules operate only on single compilation units. As such, they **cannot get an overview of the analysed system**, which is necessary for the computation of some interesting metrics.
* The computation of the metrics is for now handled in the rules. That means **metrics computation cannot be shared between rules**, and would induce unnecessary overhead if many rules conditioned violations on the same metrics. It also clutters the rules' code with metric calculation.

This project tries to address these problems through the creation of a **dedicated Metrics Framework**.

## Goals
* Create a **unified and documented framework for the computation of OO metrics** in `pmd-java`;
* **Abstract the functionality of this framework** as much as possible into `pmd-core` to ease the implementation of similar frameworks for other object-oriented languages;
* Use that framework to **refactor `GodClassRule`** as a proof of concept;
* Create at least **one additional rule** that uses the framework, for example to detect Feature Envy.

#### Optional goal
* Enable the framework to provide rules with semantically named statistical thresholds. For instance, a rule could implement a condition under the form of `ATFD >= ATFD_HIGH` after a static import of ATFD_HIGH. 

[//]: # (The values used will be  implemented in the language-specific part of the framework, and will either be taken from existing literature, or computed relatively to the project being examined.)

## Impact

>A whole family of rules can be implemented, while reusing metrics computation to keep performance.

The project will provide programmers who write rules with a straightforward interface to delegate the computation of various OO metrics. Possible rules could for example tackle such antipatterns as:

* Refused Parent Bequest: A subclass doesn't need some of the fields or methods it inherits;
* Feature Envy: A method accesses the data of another object more than its own data;
* Tradition Breaker: A subclass defines too many methods that are not inherited.

## Proposed approach

#### AST visitor
A visitor object will **roam the AST** for the project before rules are applied, and after type resolution has done so itself. The visitor will **gather statistics** about the entities of the project and their relations, in the form of counters. Examples of such counters could include :
* **For methods:** the number of distinct attributes accessed, the number of distinct methods called, the length in lines of code, the maximum nesting level of control structures...
* **For classes:** the number of accessor methods, of attributes for each visibility, the number of lines of code, the number of methods, the number of overriden methods...

A dedicated data structure will be used to hold those statistics.

#### Interface with rules
* The rules can request a specific metric to be computed from the statistics gathered at the previous stage.
* The computed results will be provided through a **Façade class**. A priori, this façade class and the statistics holder object are **language independent** and could be implemented directly in `pmd-core`, then extended by language specific implementations.

#### Performance
* **Computations are delayed until requested** by a rule, to save some overhead.
* **Computed results can be memoized** to speed up computation should another rule need the same metric. 
* Moreover, **rules that use this framework will be marked**, so that the expensive AST exploration will only be done in the case at least one rule needs it in the currently used ruleset.

#### Dependencies
The framework could somewhat rely on the **Type Resolution** framework to compute metrics such as Depth of Inheritance Tree or Average Number of Derived Classes. It could also use **Data Flow Analysis** to compute the Cyclomatic Complexity of a method for example.