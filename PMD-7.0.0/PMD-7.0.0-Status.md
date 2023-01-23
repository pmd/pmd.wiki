This document aims to provide an up-to-date status overview of where we are with PMD 7.

Last Update: 2023-01-23

## Issue Status

### Tracking issues
These should go away and be merged into only one PMD 7 tracking issue (possibly into #3898).

* #1139 [ [doc] Documentations improvements tracker #1139 ](https://github.com/pmd/pmd/issues/1139)
* #1432 [ [core] Implementation plan for property framework changes #1432 ](https://github.com/pmd/pmd/issues/1432)
* #1931 [ [all] Integrate new PMD logo #1931 ](https://github.com/pmd/pmd/issues/1931)
* #2523 [ [core] XPath Improvements for PMD 7 #2523 ](https://github.com/pmd/pmd/issues/2523)
* #2524 [ PMD 7 Miscellaneous Tasks #2524 ](https://github.com/pmd/pmd/issues/2524)
* #2612 [ [core] Ruleset schema compatibility steps #2612 ](https://github.com/pmd/pmd/issues/2612)
* #2701 [ [java] Java-grammar progress document #2701 ](https://github.com/pmd/pmd/issues/2701)
* #3898 [ PMD 7 tracking issue #3898 ](https://github.com/pmd/pmd/issues/3898)
* #3915 [ [java] Java rule changes for PMD 7 #3915 ](https://github.com/pmd/pmd/issues/3915)
* #3916 [ [core] Package consolidations for PMD 7 #3916 ](https://github.com/pmd/pmd/issues/3916)

### Definitively Done
* Core
  * `in:ast`
    * [x] #880  [ [core] Make visitors generic #880 ](https://github.com/pmd/pmd/issues/880)
    * [x] #1622 [ [core] NodeStream API #1622 ](https://github.com/pmd/pmd/pull/1622)
    * [x] #2211 [ [core] Merge JavaCC build scripts #2211 ](https://github.com/pmd/pmd/pull/2211)
    * [x] #2218 [ [core] isFindBoundary should not be an attribute #2218 ](https://github.com/pmd/pmd/issues/2218)
    * [x] #2220 [ [core] Things missing in the node stream API #2220 ](https://github.com/pmd/pmd/pull/2220)
    * [x] #2405 [ [core] Add wildcards to node stream API #2405 ](https://github.com/pmd/pmd/pull/2405)
    * [x] #2447 [ [core] Cleanup Node and AbstractNode #2447 ](https://github.com/pmd/pmd/pull/2447)
    * [x] #2460 [ Merge #2447 [core] Cleanup Node and AbstractNode in java-grammar #2460 ](https://github.com/pmd/pmd/pull/2460)
    * [x] #2589 [ [core] Add generic visitor interface in pmd-core #2589 ](https://github.com/pmd/pmd/pull/2589)
    * [x] #2602 [ [core] Remove ParserOptions #2602 ](https://github.com/pmd/pmd/issues/2602)
    * [x] #2664 [ [core] Bug with node stream drop #2664 ](https://github.com/pmd/pmd/pull/2664)
    * [x] #2746 [ [core, ...] Finish generic visitors #2746 ](https://github.com/pmd/pmd/pull/2746)
    * [x] #2886 [ [core] Deprecate old traversal methods on the Node interface #2886 ](https://github.com/pmd/pmd/pull/2886)
  * `in:pmd-internals`
    * [x] #1426 [ [core] Abstract away optional AST traversals (first step) #1426 ](https://github.com/pmd/pmd/pull/1426)
    * [x] #1446 [ [java] Use default method on generated visitor interfaces #1446 ](https://github.com/pmd/pmd/pull/1446)
    * [x] #1796 [ [core] Wire processing stages into SourceCodeProcessor #1796 ](https://github.com/pmd/pmd/pull/1796)
    * [x] #1823 [ [core] refactor: Make the children array never null #1823 ](https://github.com/pmd/pmd/pull/1823)
    * [x] #1827 [ [core] Add checker-qual dependency #1827 ](https://github.com/pmd/pmd/pull/1827)
    * [x] #2239 [ [core] Merging Javacc build scripts #2239 ](https://github.com/pmd/pmd/issues/2239)
    * [x] #3498 [ [core] Enable CPD check (pmd7) #3498 ](https://github.com/pmd/pmd/pull/3498)
  * `in:ruleset-xml`
    * [x] #1451 [ [core] RulesetFactoryCompatibility stores the whole ruleset file in memory as a string #1451 ](https://github.com/pmd/pmd/issues/1451)
    * [x] #2969 [ [core] Use ruleset loader in pmd 7 #2969 ](https://github.com/pmd/pmd/pull/2969)
    * [x] #3922 [ [core] Better error reporting for the ruleset parser #3922 ](https://github.com/pmd/pmd/pull/3922)
    * [x] #3987 [ [core] Deprecate some syntax for ruleset references (pmd7) #3987 ](https://github.com/pmd/pmd/pull/3987)
  * `is:feature-removal` :question: that's not a good category...
    * [x] #1801 [ [core] Remove dump facade #1801 ](https://github.com/pmd/pmd/pull/1801)
    * [x] #2005 [ [core] Remove statistical rule (final step) #2005 ](https://github.com/pmd/pmd/pull/2005)
    * [x] #2038 [ [core] Remove DCD #2038 ](https://github.com/pmd/pmd/issues/2038)
    * [x] #2672 [ [core] Remove deprecated things #2672 ](https://github.com/pmd/pmd/pull/2672)
    * [x] #2696 [ [core] Remove DFA #2696 ](https://github.com/pmd/pmd/pull/2696)
  * `in:cli`
    * [x] #2234 [ [core] Consolidate PMD CLI into a single command #2234 ](https://github.com/pmd/pmd/issues/2234)
    * [x] #3828 [ [core] Progress reporting #3828 ](https://github.com/pmd/pmd/issues/3828)
    * [x] #3866 [ [core] Add CLI Progress Bar #3866 ](https://github.com/pmd/pmd/pull/3866)
    * [x] #4059 [ [core] Use PicoCli and unify PMD usage under a single main #4059 ](https://github.com/pmd/pmd/pull/4059)
    * [x] #4233 [ [cli] Move CLI progressbar rendering to pmd-cli #4233 ](https://github.com/pmd/pmd/pull/4233)
  * `in:metrics`
    * [x] #2292 [ [core] Simplify metrics framework (for PMD 7) #2292 ](https://github.com/pmd/pmd/pull/2292)
    * [x] #3162 [ [core] Update metrics framework and some rules #3162 ](https://github.com/pmd/pmd/pull/3162)
  * `in:cpd`
    * [x] #2371 [ [core] Generify GenericToken, cleanup Token managers & CPD #2371 ](https://github.com/pmd/pmd/pull/2371)
    * [x] #2753 [ [cpd] Remove some generated source files we don't use #2753 ](https://github.com/pmd/pmd/pull/2753)
  * `dependencies`
    * [x] #2905 [ [core] Update kotest to 4.3.1 #2905 ](https://github.com/pmd/pmd/pull/2905)
  * Property API
    * [x] #2450 [ [core] Update remaining properties to use PropertyFactory #2450 ](https://github.com/pmd/pmd/pull/2450)
  * ANTLR Support
    * [x] #1658 [ [core] Node support for Antlr-based languages #1658 ](https://github.com/pmd/pmd/pull/1658)
    * [x] #1698 [ [core,swift] Antlr Base Parser adapter and Swift Implementation #1698 ](https://github.com/pmd/pmd/pull/1698)
    * [x] #1774 [ [core] Antlr visitor rules #1774 ](https://github.com/pmd/pmd/pull/1774)
    * [x] #2463 [ [core,swift] Refactor antlr implementation #2463 ](https://github.com/pmd/pmd/pull/2463)
  * Renderer and Reporting and Violation API
    * [x] #2055 [ [core] Violation suppressors #2055 ](https://github.com/pmd/pmd/pull/2055)
    * [x] #3203 [ [core] Replace RuleViolationFactory implementations with ViolationDecorator #3203 ](https://github.com/pmd/pmd/issues/3203)
    * [x] #3902 [ [core] Violation decorators #3902 ](https://github.com/pmd/pmd/issues/3902)
    * [x] #4050 [ [core] Implement violation decorators #4050 ](https://github.com/pmd/pmd/pull/4050)
    * [x] #4057 [ [core] Fix lazy init for allSuppressors in DefaultRuleViolationFactory #4057 ](https://github.com/pmd/pmd/pull/4057)
  * Error Handling and Reporting
    * [x] #2808 [ [core] Consider some Errors recoverable #2808 ](https://github.com/pmd/pmd/pull/2808)
    * [x] #2821 [ [core] Rule processing error filenames are missing paths #2821 ](https://github.com/pmd/pmd/issues/2821)
    * [x] #2885 [ [core] Error recovery mode #2885 ](https://github.com/pmd/pmd/issues/2885)
    * [x] #2901 [ [core] Add error recovery mode #2901 ](https://github.com/pmd/pmd/pull/2901)
    * [x] #3892 [ [core] Abort on semantic errors #3892 ](https://github.com/pmd/pmd/pull/3892)
  * `unlabelled`
    * [x] #1785 [ [core] Allow abstract node types to be valid rulechain visits #1785 ](https://github.com/pmd/pmd/issues/1785)
    * [x] #2035 [ [core] Remove incomplete language modules #2035 ](https://github.com/pmd/pmd/pull/2035)
    * [x] #2198 [ [core] Replace Ruleset file filters with predicates #2198 ](https://github.com/pmd/pmd/pull/2198)
    * [x] #2248 [ [core] Cleanup language version handlers #2248 ](https://github.com/pmd/pmd/pull/2248)
    * [x] #2490 [ [core] Simplify the rulechain #2490 ](https://github.com/pmd/pmd/pull/2490)
    * [x] #2499 [ [core] Support for ANTLR based grammars with Swift as an example language #2499 ](https://github.com/pmd/pmd/issues/2499)
    * [x] #2706 [ [java] Rename visitor methods to reduce overloading #2706 ](https://github.com/pmd/pmd/pull/2706)
    * [x] #2742 [ [core] Remove deprecated things about rules #2742 ](https://github.com/pmd/pmd/pull/2742)
    * [x] #3085 [ [core] Improve Parser interface #3085 ](https://github.com/pmd/pmd/pull/3085)
    * [x] #3692 [ [core] Analysis listeners #3692 ](https://github.com/pmd/pmd/pull/3692)
    * [x] #3784 [ [core] Text documents epic #3784 ](https://github.com/pmd/pmd/issues/3784)
    * [x] #3810 [ [core] Remove processing stages #3810 ](https://github.com/pmd/pmd/pull/3810)
    * [x] #3819 [ [core] Merge PmdAnalysis into pmd/7.0.x #3819 ](https://github.com/pmd/pmd/pull/3819)
    * [x] #3893 [ [core] Text documents #3893 ](https://github.com/pmd/pmd/pull/3893)
    * [x] #3918 [ [core] Make LanguageRegistry non static #3918 ](https://github.com/pmd/pmd/issues/3918)
    * [x] #3969 [ [core] Replace commons-io (pmd7 merge) #3969 ](https://github.com/pmd/pmd/pull/3969)
    * [x] #4035 [ [core] ConcurrentModificationException in DefaultRuleViolationFactory #4035 ](https://github.com/pmd/pmd/issues/4035)
    * [x] #4044 [ [core] Text documents escapes #4044 ](https://github.com/pmd/pmd/pull/4044)
    * [x] #4049 [ [core] Make LanguageRegistry not static #4049 ](https://github.com/pmd/pmd/pull/4049)
    * [x] #4068 [ [javacc] Make token constants file internal API #4068 ](https://github.com/pmd/pmd/pull/4068)
    * [x] #4259 [ [core] Use jar filesystem provider for zip files (pmd7) #4259 ](https://github.com/pmd/pmd/pull/4259)
* `in:documentation`
  * Logo
    * [x] #2496 [Update PMD 7 Logo on landing page #2496](https://github.com/pmd/pmd/issues/2496)
    * [x] #2497 [PMD 7 Logo page #2497](https://github.com/pmd/pmd/issues/2497)
    * [x] #2498 [Update PMD 7 Logo in documentation #2498](https://github.com/pmd/pmd/issues/2498)
    * [x] #2553 [ [doc] Create a logo page for the new logo #2553 ](https://github.com/pmd/pmd/pull/2553)
    * [x] #2785 [ [doc] Update PMD 7 Logo #2785 ](https://github.com/pmd/pmd/pull/2785)
  * Developer Documentation
    * [x] #1881 [ [doc] Add ANTLR documentation #1881 ](https://github.com/pmd/pmd/pull/1881)
    * [x] #3496 [ [doc] Improve Antlr documentation #3496 ](https://github.com/pmd/pmd/pull/3496)
  * Dependencies
      * [x] #2795 [ [doc] Upgrade libraries (bootstrap, fontawesome, jquery, ...) #2795 ](https://github.com/pmd/pmd/pull/2795)
* `in:xpath`
  * [x] #1825 [ [core] Support NoAttribute for XPath #1825 ](https://github.com/pmd/pmd/pull/1825)
  * [x] #1826 [ [core] Remove default implementation of getXPathNodeName #1826 ](https://github.com/pmd/pmd/pull/1826)
  * [x] #1687 [ [core] Deprecate and Remove XPath 1.0 support #1687 ](https://github.com/pmd/pmd/issues/1687)
  * [x] #2614 [ [core] Upgrade Saxon, remove Jaxen #2614 ](https://github.com/pmd/pmd/pull/2614)
  * [x] #3207 [ [core] Make more rules be recognized as rulechain (saxon HE) #3207 ](https://github.com/pmd/pmd/pull/3207)
  * [x] #3815 [ [core] Update Saxon HE to 10.7 #3815 ](https://github.com/pmd/pmd/issues/3815)
  * [x] #3833 [ [core] Update saxon to 10.7 #3833 ](https://github.com/pmd/pmd/pull/3833)
* `in:testing`
  * [x] #2807 [ [core] Pmd7 test cleanups #2807 ](https://github.com/pmd/pmd/pull/2807)
  * [x] #1824 [ pmd-lang-test: Improvement to check node position #1824 ](https://github.com/pmd/pmd/pull/1824)

* Miscellaneous
  * `in:pmd-internals`
    * [x] #3657 [ [ci] Dogfood for PMD 7 #3657 ](https://github.com/pmd/pmd/pull/3657)
  * `in:testing`
    * [x] #3945 [ Migrate to JUnit5 - Part 1 #3945 ](https://github.com/pmd/pmd/pull/3945)
    * [x] #4028 [ Migrate to JUnit5 - Part 2 #4028 ](https://github.com/pmd/pmd/pull/4028)
    * [x] #4234 [ [test] Tests that change the logging level do not work #4234 ](https://github.com/pmd/pmd/issues/4234)
    * [x] #4263 [ [test] Properly reset log level in slf4j-simple #4263 ](https://github.com/pmd/pmd/pull/4263)
  * `in:cli`
    * [x] #4079 [ [cli] Split off CLI implementation into a pmd-cli submodule #4079 ](https://github.com/pmd/pmd/issues/4079)
  * Logging
    * [x] #896  [ [all] Use slf4j #896 ](https://github.com/pmd/pmd/issues/896)
    * [x] #3789 [ [all] Use slf4j and SimpleLogger #3789 ](https://github.com/pmd/pmd/pull/3789)
    * [x] #4023 [ Downgrade slf4j to 1.7.36 #4023 ](https://github.com/pmd/pmd/pull/4023)
  * unlabelled
    * [x] #1431 [ [ui] Remove old GUI applications (designerold, bgastviewer) #1431 ](https://github.com/pmd/pmd/pull/1431)
    * [x] #1663 [ Call For Logo #1663 ](https://github.com/pmd/pmd/issues/1663)
    * [x] #2022 [ [java,apex] Remove deprecated and unused rules #2022 ](https://github.com/pmd/pmd/pull/2022)
    * [x] #3233 [ [ci] Upgrade build scripts (pmd7 merge) #3233 ](https://github.com/pmd/pmd/pull/3233)
    * [x] #3399 [ [ci] Stop autogenerating ruleset from branch differences #3399 ](https://github.com/pmd/pmd/pull/3399)
    * [x] #3871 [ [ci] Add apex projects for regression testing (pmd7) #3871 ](https://github.com/pmd/pmd/pull/3871)
    * [x] #4080 [ [ant] Split off Ant integration into a new submodule #4080 ](https://github.com/pmd/pmd/issues/4080)
    * [x] #4089 [ [ant] Move ant integration to a new pmd-ant module #4089 ](https://github.com/pmd/pmd/pull/4089)
    * [x] #4194 [ Upgrade kotlin to 1.7.20 (pmd7) #4194 ](https://github.com/pmd/pmd/pull/4194)
* Language specific
  * Apex
    * [x] #1648 [ [apex,vf] Remove CodeClimate dependency #1648 ](https://github.com/pmd/pmd/issues/1648)
    * [x] #1702 [ [apex,vf] Fix #1648 - Remove CodeClimate dependency #1702 ](https://github.com/pmd/pmd/pull/1702)
    * [x] #1750 [ [apex] Remove apex statistical rules #1750 ](https://github.com/pmd/pmd/pull/1750)
    * [x] #2667 [ [apex] Integrate nawforce/ApexLink to build robust Unused rule #2667 ](https://github.com/pmd/pmd/issues/2667) done
    * [x] #2830 [ [apex] Apexlink POC #2830 ](https://github.com/pmd/pmd/pull/2830)
    * [x] #2836 [ [apex] Remove Apex ProjectMirror #2836 ](https://github.com/pmd/pmd/pull/2836)
    * `in:ast`
      * [x] #1937 [ [apex] Apex should only have a single RootNode #1937 ](https://github.com/pmd/pmd/issues/1937)
      * [x] #2491 [ [apex] Make apex have a single RootNode #2491 ](https://github.com/pmd/pmd/pull/2491)
      * [x] #2661 [ [apex] Make apex visitor generic #2661 ](https://github.com/pmd/pmd/pull/2661)
  * CPP
    * [x] #2360 [ [cpp] Use new javacc wrapper script in C++ module #2360 ](https://github.com/pmd/pmd/pull/2360)
  * HTML
    * [x] #3931 [ [html] Add support for HTML using jsoup parser (pmd7) #3931 ](https://github.com/pmd/pmd/pull/3931)
  * Java
    * `in:ast`
      * [x] #905  [ [java] Add new node for anonymous class declaration #905 ](https://github.com/pmd/pmd/issues/905)
      * [x] #910  [ [java] AST inconsistency between primitive and reference type arrays #910 ](https://github.com/pmd/pmd/issues/910)
      * [x] #997  [ [java] Java8 parsing corner case with annotated array types #997 ](https://github.com/pmd/pmd/issues/997)
      * [x] #998  [ [java] AST inconsistencies around FormalParameter #998 ](https://github.com/pmd/pmd/issues/998)
      * [x] #1019 [ [java] Breaking Java Grammar changes for PMD 7.0.0 #1019 ](https://github.com/pmd/pmd/issues/1019)
      * [x] #1128 [ [java] Improve ASTLocalVariableDeclaration #1128 ](https://github.com/pmd/pmd/issues/1128)
      * [x] #1150 [ [java] ClassOrInterfaceType AST improvements #1150 ](https://github.com/pmd/pmd/issues/1150)
      * [x] #1367 [ [java] Parsing error on annotated inner class #1367 ](https://github.com/pmd/pmd/issues/1367)
      * [x] #1659 [ [java] Remove visitor decorators #1659 ](https://github.com/pmd/pmd/pull/1659)
      * [x] #1661 [ [java] About operator nodes #1661 ](https://github.com/pmd/pmd/issues/1661)
      * [x] #1759 [ [java] New expression and type grammar #1759 ](https://github.com/pmd/pmd/pull/1759)
      * [x] #1855 [ [java] Make new java expression grammar stricter #1855 ](https://github.com/pmd/pmd/pull/1855)
      * [x] #1856 [ [java] Hide internal AST api #1856 ](https://github.com/pmd/pmd/pull/1856)
      * [x] #1857 [ [java] Make ClassLiteral not an ASTLiteral #1857 ](https://github.com/pmd/pmd/pull/1857)
      * [x] #1872 [ [java] Remove ParenthesizedExpr #1872 ](https://github.com/pmd/pmd/pull/1872)
      * [x] #1875 [ [java] Move annotations inside the node they apply to #1875 ](https://github.com/pmd/pmd/pull/1875)
      * [x] #1888 [ [java] Remove Name nodes in Import- and PackageDeclaration #1888 ](https://github.com/pmd/pmd/pull/1888)
      * [x] #1890 [ [java] Merge different increment/decrement expressions #1890 ](https://github.com/pmd/pmd/pull/1890)
      * [x] #1897 [ [java] Improve try-with-resources grammar #1897 ](https://github.com/pmd/pmd/pull/1897)
      * [x] #1927 [ [java] Refactor annotation suppression #1927 ](https://github.com/pmd/pmd/pull/1927)
      * [x] #1979 [ [java] Make binary operators left-recursive #1979 ](https://github.com/pmd/pmd/pull/1979)
      * [x] #1980 [ [java] Separate receiver parameter from formal parameter #1980 ](https://github.com/pmd/pmd/pull/1980)
      * [x] #1981 [ [java] Simplify array allocation expressions #1981 ](https://github.com/pmd/pmd/pull/1981)
      * [x] #2034 [ [java] Align method and constructor declaration grammar #2034 ](https://github.com/pmd/pmd/pull/2034)
      * [x] #2039 [ [java] Grammar type expr #2039 ](https://github.com/pmd/pmd/pull/2039)
      * [x] #2120 [ [java] Extract language level checks from parser #2120 ](https://github.com/pmd/pmd/pull/2120)
      * [x] #2155 [ [java] Merge prefix/postfix expressions into one node #2155 ](https://github.com/pmd/pmd/pull/2155)
      * [x] #2164 [ [java] Improve statement grammar #2164 ](https://github.com/pmd/pmd/pull/2164)
      * [x] #2166 [ [java] Make nodes have access to their text #2166 ](https://github.com/pmd/pmd/pull/2166)
      * [x] #2202 [ [java] Extract CatchParameter from FormalParameter #2202 ](https://github.com/pmd/pmd/pull/2202)
      * [x] #2203 [ [java] Leftovers about Dimensionable & type annotations #2203 ](https://github.com/pmd/pmd/pull/2203)
      * [x] #2204 [ [java] Refactor switch grammar #2204 ](https://github.com/pmd/pmd/pull/2204)
      * [x] #2259 [ [java] Rework AccessNode #2259 ](https://github.com/pmd/pmd/pull/2259)
      * [x] #2271 [ [java] Add supertype for "list nodes" #2271 ](https://github.com/pmd/pmd/pull/2271)
      * [x] #2272 [ [java] Make enum body track trailing comma/semi #2272 ](https://github.com/pmd/pmd/pull/2272)
      * [x] #2273 [ [java] Make lambda expression not a methodlike #2273 ](https://github.com/pmd/pmd/pull/2273)
      * [x] #2282 [ [java] Use single node for annotations #2282 ](https://github.com/pmd/pmd/pull/2282)
      * [x] #2300 [ [java] Flatten body declarations #2300 ](https://github.com/pmd/pmd/pull/2300)
      * [x] #2715 [ [java] Add void type node to replace ResultType #2715 ](https://github.com/pmd/pmd/pull/2715)
      * [x] #2777 [ [java] Implement constant values #2777 ](https://github.com/pmd/pmd/pull/2777)
      * [x] #2887 [ [java] Add some methods to java AST #2887 ](https://github.com/pmd/pmd/pull/2887)
      * [x] #3749 [ [java] Improve isOverridden in ASTMethodDeclaration #3749 ](https://github.com/pmd/pmd/issues/3749)
      * [x] #3757 [ [java] Improve ASTMethodDeclaration::isOverridden #3757 ](https://github.com/pmd/pmd/pull/3757)
      * [x] #3906 [ [java] Remove deprecated nodes #3906 ](https://github.com/pmd/pmd/pull/3906)
    * `in:grammar`
      * [x] #2119 [ [java] Parser exception for parameterized constructor call #2119 ](https://github.com/pmd/pmd/issues/2119)
      * [x] #2260 [ [java] Fix octal literals #2260 ](https://github.com/pmd/pmd/pull/2260)
      * [x] #2869 [ [java] Remove weird trailing characters #2869 ](https://github.com/pmd/pmd/pull/2869)
      * [x] #3890 [ [java] Improve module grammar #3890 ](https://github.com/pmd/pmd/pull/3890)
      * [x] #4237 [ [java] Cleanup handling of Java comments #4237 ](https://github.com/pmd/pmd/pull/4237)
    * `in:symbol-table`
      * [x] #1566 [ [java] Symbol reference framework #1566 ](https://github.com/pmd/pmd/pull/1566)
      * [x] #2178 [ [java] Reflected symbol implementations #2178 ](https://github.com/pmd/pmd/pull/2178)
      * [x] #2228 [ [java] Symbol tables for imports #2228 ](https://github.com/pmd/pmd/pull/2228)
      * [x] #2281 [ [java] Implement AST-based symbols #2281 ](https://github.com/pmd/pmd/pull/2281)
      * [x] #2309 [ [java] Add symbol tables for local declarations #2309 ](https://github.com/pmd/pmd/pull/2309)
      * [x] #2366 [ [java] Remove qualified names #2366 ](https://github.com/pmd/pmd/pull/2366)
      * [x] #2381 [ [java] Refactor java processing into a context object #2381 ](https://github.com/pmd/pmd/pull/2381)
      * [x] #2387 [ [java] Add record support to the newer symbol table #2387 ](https://github.com/pmd/pmd/pull/2387)
      * [x] #2389 [ [java] Implement AST disambiguation #2389 ](https://github.com/pmd/pmd/pull/2389)
      * [x] #2601 [ [java] Rewrite symbol table #2601 ](https://github.com/pmd/pmd/pull/2601)
      * [x] #2793 [ [java] Fix AST symbols for annotations & records #2793 ](https://github.com/pmd/pmd/pull/2793)
      * [x] #2878 [ [java] Fix stackoverflow on nested anon ctor call #2878 ](https://github.com/pmd/pmd/pull/2878)
      * [x] #3750 [ [java] Make symbol table support instanceof pattern bindings #3750 ](https://github.com/pmd/pmd/issues/3750)
      * [x] #3752 [ [java] Expose annotations in symbol API #3752 ](https://github.com/pmd/pmd/issues/3752)
      * [x] #3755 [ [java] Implement pattern binding scoping #3755 ](https://github.com/pmd/pmd/pull/3755)
      * [x] #3763 [ [java] Ambiguous reference error in valid code #3763 ](https://github.com/pmd/pmd/issues/3763)
      * [x] #3764 [ [java] Fix #3763 - ambiguity error #3764 ](https://github.com/pmd/pmd/pull/3764)
      * [x] #3827 [ [java] Fix handling of classes with dollars in their names #3827 ](https://github.com/pmd/pmd/pull/3827)
      * [x] #3839 [ [java] Remove old symtable #3839 ](https://github.com/pmd/pmd/pull/3839)
      * [x] #4243 [ [java] Expose symbol annotations #4243 ](https://github.com/pmd/pmd/pull/4243)
    * `in:type-resolution`
      * [x] #1124 [ [java] ImmutableList implementation in the qname codebase #1124 ](https://github.com/pmd/pmd/issues/1124)
      * [x] #1207 [ [java] Resolve explicit types using FQCNs, without hitting the classloader #1207 ](https://github.com/pmd/pmd/issues/1207)
      * [x] #2689 [ [java] New type resolution #2689 ](https://github.com/pmd/pmd/pull/2689)
      * [x] #2819 [ [java] GLB bugs in pmd 7 #2819 ](https://github.com/pmd/pmd/issues/2819)
      * [x] #3645 [ [java] SupertypeCheckCache - exclude also subtypes from caching #3645 ](https://github.com/pmd/pmd/pull/3645)
      * [x] #3891 [ [java] Make type resolution not lazy #3891 ](https://github.com/pmd/pmd/pull/3891)
      * [x] #3912 [ [java] Fix IndexOutOfBoundsException with lambda that has wrong shape #3912 ](https://github.com/pmd/pmd/pull/3912)
      * [x] #4245 [ [java] Support for annotations in types #4245 ](https://github.com/pmd/pmd/pull/4245)
    * `in:pmd-internals`
      * [x] #864  [ [java] Similar/duplicated implementations for determining FQCN #864 ](https://github.com/pmd/pmd/issues/864)
    * `in:xpath`
      * [x] #2917 [ [java] New Java XPath functions #2917 ](https://github.com/pmd/pmd/pull/2917)
    * Java Version Support
      * [x] #3120 [ [java] Java 16 support (pmd7) #3120 ](https://github.com/pmd/pmd/pull/3120)
      * [x] #3414 [ [java] Support JDK 17 (LTS) (PMD 7) #3414 ](https://github.com/pmd/pmd/pull/3414)
      * [x] #3838 [ [java] Merge "Support JDK 18 #3837" into pmd/7.0.x #3838 ](https://github.com/pmd/pmd/pull/3838)
      * [x] #4039 [ [java] Support Java 19 (pmd7) #4039 ](https://github.com/pmd/pmd/pull/4039)
    * Violation Suppressing
      * [x] #520  [ [java] Allow @SuppressWarnings with constants instead of literals #520 ](https://github.com/pmd/pmd/issues/520)
    * unlabelled
      * [x] #1490 [ [java] Remove module java8 and merge tests into java #1490 ](https://github.com/pmd/pmd/pull/1490)
      * [x] #1772 [ [java] Remove java statistical rules #1772 ](https://github.com/pmd/pmd/pull/1772)
      * [x] #2324 [ [java] Remove old multifile implementation #2324 ](https://github.com/pmd/pmd/pull/2324)
      * [x] #2665 [ [java] Name disambiguation in annotations #2665 ](https://github.com/pmd/pmd/pull/2665)
      * [x] #2788 [ [java] Merge Java-grammar into 7.0.x #2788 ](https://github.com/pmd/pmd/pull/2788)
      * [x] #3113 [ [java] Usage resolution for java variables #3113 ](https://github.com/pmd/pmd/pull/3113)
      * [x] #3270 [ [java] Improve resilience to broken classpath #3270 ](https://github.com/pmd/pmd/pull/3270)
      * [x] #3647 [ [java] Fixes for new regression tester errors #3647 ](https://github.com/pmd/pmd/pull/3647)
      * [x] #3671 [ [java] Fix unused variable/field detection with unary expressions #3671 ](https://github.com/pmd/pmd/pull/3671)
      * [x] #3842 [ [java] Move things from JavaRuleUtil to JavaAstUtils #3842 ](https://github.com/pmd/pmd/pull/3842)
      * [x] #4238 [ [java] Make LawOfDemeter not use the rulechain #4238 ](https://github.com/pmd/pmd/pull/4238)
      * [x] #4261 [ [java] Fix sonar build (pmd7) #4261 ](https://github.com/pmd/pmd/pull/4261)
      * [x] #4276 [ [java] Add test for lambda in record compact constructor (pmd7) #4276 ](https://github.com/pmd/pmd/pull/4276)
    * Rule Changes
      * [x] #2973 [ [java] New rule: UnnecessaryBoxing #2973 ](https://github.com/pmd/pmd/issues/2973)
      * [x] #3448 [ [java] Remove deprecated rules in pmd 7 #3448 ](https://github.com/pmd/pmd/pull/3448)
      * [x] #3986 [ [java] Merge rules that check for empty things (pmd7) #3986 ](https://github.com/pmd/pmd/pull/3986)
    * Rule Updates for new grammar
      * [x] #2778 [ [java] Use ignore annotations for rule tests #2778 ](https://github.com/pmd/pmd/pull/2778)
      * [x] #2794 [ [java] Update UnusedAssignmentRule to PMD 7 grammar #2794 ](https://github.com/pmd/pmd/pull/2794)
      * [x] #2800 [ [java] Update MissingOverride to pmd 7 grammar #2800 ](https://github.com/pmd/pmd/pull/2800)
      * [x] #2802 [ [java] Update comment rules for java #2802 ](https://github.com/pmd/pmd/pull/2802)
      * [x] #2897 [ [java] Update UnnecessaryFullyQualifiedName #2897 ](https://github.com/pmd/pmd/pull/2897)
      * [x] #2899 [ [java] Update many java rules #2899 ](https://github.com/pmd/pmd/pull/2899)
      * [x] #2900 [ [java] Update UselessParentheses #2900 ](https://github.com/pmd/pmd/pull/2900)
      * [x] #3086 [ [java] Update security rules for pmd7 #3086 ](https://github.com/pmd/pmd/pull/3086)
      * [x] #3116 [ [java] Update a few more rules in bestpractices #3116 ](https://github.com/pmd/pmd/pull/3116)
      * [x] #3126 [ [java] Update ForLoopCanBeForeach #3126 ](https://github.com/pmd/pmd/pull/3126)
      * [x] #3127 [ [java] Update ArrayIsStoredDirectly and MethodReturnsInternalArray #3127 ](https://github.com/pmd/pmd/pull/3127)
      * [x] #3171 [ [java] Update rule UseStringBufferForStringAppends #3171 ](https://github.com/pmd/pmd/pull/3171)
      * [x] #3172 [ [java] Update rule UseIOStreamsWithApacheCommonsFileItem #3172 ](https://github.com/pmd/pmd/pull/3172)
      * [x] #3176 [ [java] Update junit annotation rules #3176 ](https://github.com/pmd/pmd/pull/3176)
      * [x] #3177 [ [java] Update rule LooseCoupling #3177 ](https://github.com/pmd/pmd/pull/3177)
      * [x] #3178 [ [java] Update rule OneDeclarationPerLine #3178 ](https://github.com/pmd/pmd/pull/3178)
      * [x] #3179 [ [java] Update rule PreserveStackTrace #3179 ](https://github.com/pmd/pmd/pull/3179)
      * [x] #3180 [ [java] Update replace x with x rules #3180 ](https://github.com/pmd/pmd/pull/3180)
      * [x] #3181 [ [java] Update rule UseTryWithResources #3181 ](https://github.com/pmd/pmd/pull/3181)
      * [x] #3182 [ [java] Update rule UseVarargs #3182 ](https://github.com/pmd/pmd/pull/3182)
      * [x] #3187 [ [java] Update rule UseArraysAsList #3187 ](https://github.com/pmd/pmd/pull/3187)
      * [x] #3188 [ [java] Update CommentDefaultAccessModifier #3188 ](https://github.com/pmd/pmd/pull/3188)
      * [x] #3189 [ [java] Update rule LinguisticNaming #3189 ](https://github.com/pmd/pmd/pull/3189)
      * [x] #3191 [ [java] Update rule BrokenNullCheck #3191 ](https://github.com/pmd/pmd/pull/3191)
      * [x] #3194 [ [java] Update rule UnnecessaryModifier #3194 ](https://github.com/pmd/pmd/pull/3194)
      * [x] #3199 [ [java] Update rule PrematureDeclaration #3199 ](https://github.com/pmd/pmd/pull/3199)
      * [x] #3204 [ [java] Update rule UnnecessaryCast, make it flag any unnecessary cast #3204 ](https://github.com/pmd/pmd/pull/3204)
      * [x] #3227 [ [java] Update rule OnlyOneReturn #3227 ](https://github.com/pmd/pmd/pull/3227)
      * [x] #3229 [ [java] Update FieldDeclarationsShouldBeAtStartOfClass #3229 ](https://github.com/pmd/pmd/pull/3229)
      * [x] #3253 [ [java] Update rule UseDiamondOperator #3253 ](https://github.com/pmd/pmd/pull/3253)
      * [x] #3271 [ [java] Update rule OptimizableToArrayCall #3271 ](https://github.com/pmd/pmd/pull/3271)
      * [x] #3278 [ [java] Update rule InsufficientStringBufferDeclaration #3278 ](https://github.com/pmd/pmd/pull/3278)
      * [x] #3297 [ [java] Update rule AvoidRethrowingException #3297 ](https://github.com/pmd/pmd/pull/3297)
      * [x] #3298 [ [java] Update rule AbstractClassWithoutAnyMethod #3298 ](https://github.com/pmd/pmd/pull/3298)
      * [x] #3308 [ [java] Update ExcessiveSomething rules #3308 ](https://github.com/pmd/pmd/pull/3308)
      * [x] #3309 [ [java] Update DoNotExtendJavaLangError #3309 ](https://github.com/pmd/pmd/pull/3309)
      * [x] #3310 [ [java] Update rule ExceptionAsFlowControl #3310 ](https://github.com/pmd/pmd/pull/3310)
      * [x] #3311 [ [java] Extract reaching definitions analysis out of UnusedAssignmentRule #3311 ](https://github.com/pmd/pmd/pull/3311)
      * [x] #3335 [ [java] Update rule ConsecutiveLiteralAppends #3335 ](https://github.com/pmd/pmd/pull/3335)
      * [x] #3358 [ [java] Update ConstructorCallsOverridableMethod #3358 ](https://github.com/pmd/pmd/pull/3358)
      * [x] #3364 [ [java] New rule UnnecessaryBoxing #3364 ](https://github.com/pmd/pmd/pull/3364)
      * [x] #3381 [ [java] Update ReturnFromFinallyBlock #3381 ](https://github.com/pmd/pmd/pull/3381)
      * [x] #3384 [ [java] Update many Java rules #3384 ](https://github.com/pmd/pmd/pull/3384)
      * [x] #3386 [ [java] Update BigIntegerInstantiation #3386 ](https://github.com/pmd/pmd/pull/3386)
      * [x] #3389 [ [java] Update rules Suspicious[Equals/Hashcode]MethodName #3389 ](https://github.com/pmd/pmd/pull/3389)
      * [x] #3390 [ [java] Update rule IdempotentOperations #3390 ](https://github.com/pmd/pmd/pull/3390)
      * [x] #3391 [ [java] Update rule DontImportSun #3391 ](https://github.com/pmd/pmd/pull/3391)
      * [x] #3394 [ [java] Update rule AvoidInstantiatingObjectsInLoops #3394 ](https://github.com/pmd/pmd/pull/3394)
      * [x] #3395 [ [java] Update rule AvoidCalendarDateCreation #3395 ](https://github.com/pmd/pmd/pull/3395)
      * [x] #3396 [ [java] Update rule ComparisonWithNaN #3396 ](https://github.com/pmd/pmd/pull/3396)
      * [x] #3397 [ [java] Update rule CollapsibleIfStatements #3397 ](https://github.com/pmd/pmd/pull/3397)
      * [x] #3398 [ [java] Update rule AvoidUsingOctalValues #3398 ](https://github.com/pmd/pmd/pull/3398)
      * [x] #3404 [ [java] Update ClassWithOnlyPrivateConstructorsShouldBeFinal #3404 ](https://github.com/pmd/pmd/pull/3404)
      * [x] #3405 [ [java] Update AvoidUncheckedExceptionsInSignatures #3405 ](https://github.com/pmd/pmd/pull/3405)
      * [x] #3408 [ [java] Update rule AvoidArrayLoops #3408 ](https://github.com/pmd/pmd/pull/3408)
      * [x] #3418 [ [java] Update rule UnnecessaryWrapperObjectCreation #3418 ](https://github.com/pmd/pmd/pull/3418)
      * [x] #3449 [ [java] Update rule SimplifyConditional #3449 ](https://github.com/pmd/pmd/pull/3449)
      * [x] #3450 [ [java] Update rule SimplifiedTernary #3450 ](https://github.com/pmd/pmd/pull/3450)
      * [x] #3457 [ [java] Update rule UseUtilityClass #3457 ](https://github.com/pmd/pmd/pull/3457)
      * [x] #3458 [ [java] Update rule SwitchDensity #3458 ](https://github.com/pmd/pmd/pull/3458)
      * [x] #3471 [ [java] Update ReturnFromFinallyBlock (follow up) #3471 ](https://github.com/pmd/pmd/pull/3471)
      * [x] #3472 [ [java] Update rule UnsynchronizedStaticFormatter #3472 ](https://github.com/pmd/pmd/pull/3472)
      * [x] #3473 [ [java] Update many Java rules (follow up) #3473 ](https://github.com/pmd/pmd/pull/3473)
      * [x] #3474 [ [java] Update rule NonThreadSafeSingleton #3474 ](https://github.com/pmd/pmd/pull/3474)
      * [x] #3477 [ [java] Update rule UseProperClassLoader #3477 ](https://github.com/pmd/pmd/pull/3477)
      * [x] #3478 [ [java] Update rule UseLocaleWithCaseConversions #3478 ](https://github.com/pmd/pmd/pull/3478)
      * [x] #3479 [ [java] Update rule UseEqualsToCompareStrings #3479 ](https://github.com/pmd/pmd/pull/3479)
      * [x] #3483 [ [java] Update rule UseCorrectExceptionLogging #3483 ](https://github.com/pmd/pmd/pull/3483)
      * [x] #3485 [ [java] Update rule UnusedNullCheckInEquals #3485 ](https://github.com/pmd/pmd/pull/3485)
      * [x] #3510 [ [java] Update LawOfDemeter #3510 ](https://github.com/pmd/pmd/pull/3510)
      * [x] #3511 [ [java] Update CheckSkipResult #3511 ](https://github.com/pmd/pmd/pull/3511)
      * [x] #3512 [ [java] Update rule InvalidLogMessageFormat #3512 ](https://github.com/pmd/pmd/pull/3512)
      * [x] #3522 [ [java] Update rule AvoidAccessibilityAlteration #3522 ](https://github.com/pmd/pmd/pull/3522)
      * [x] #3523 [ [java] Update rule UnnecessaryConversionTemporary #3523 ](https://github.com/pmd/pmd/pull/3523)
      * [x] #3524 [ [java] Update rule UnnecessaryCaseChange #3524 ](https://github.com/pmd/pmd/pull/3524)
      * [x] #3525 [ [java] Update rule UnnecessaryBooleanAssertion #3525 ](https://github.com/pmd/pmd/pull/3525)
      * [x] #3526 [ [java] Update rule UnconditionalIfStatement #3526 ](https://github.com/pmd/pmd/pull/3526)
      * [x] #3527 [ [java] Update rule SuspiciousOctalEscape #3527 ](https://github.com/pmd/pmd/pull/3527)
      * [x] #3528 [ [java] Update rule StringBufferInstantiationWithChar #3528 ](https://github.com/pmd/pmd/pull/3528)
      * [x] #3529 [ [java] Update rule StaticEJBFieldShouldBeFinal #3529 ](https://github.com/pmd/pmd/pull/3529)
      * [x] #3530 [ [java] Update rule SingletonClassReturningNewInstance #3530 ](https://github.com/pmd/pmd/pull/3530)
      * [x] #3531 [ [java] Update rule SingleMethodSingleton #3531 ](https://github.com/pmd/pmd/pull/3531)
      * [x] #3533 [ [java] Update rule ReturnEmptyCollectionRatherThanNull #3533 ](https://github.com/pmd/pmd/pull/3533)
      * [x] #3534 [ [java] Update rule ProperCloneImplementation #3534 ](https://github.com/pmd/pmd/pull/3534)
      * [x] #3535 [ [java] Update rule OverrideBothEqualsAndHashcode #3535 ](https://github.com/pmd/pmd/pull/3535)
      * [x] #3536 [ [java] Update rule NonCaseLabelInSwitchStatement #3536 ](https://github.com/pmd/pmd/pull/3536)
      * [x] #3537 [ [java] Update rule MissingStaticMethodInNonInstantiatableClass #3537 ](https://github.com/pmd/pmd/pull/3537)
      * [x] #3545 [ [java] Update rule MisplacedNullCheck #3545 ](https://github.com/pmd/pmd/pull/3545)
      * [x] #3546 [ [java] Update rule JumbledIncrementer #3546 ](https://github.com/pmd/pmd/pull/3546)
      * [x] #3547 [ [java] Update rule DontUseFloatTypeForLoopIndices #3547 ](https://github.com/pmd/pmd/pull/3547)
      * [x] #3548 [ [java] Update rule DoNotCallGarbageCollectionExplicitly #3548 ](https://github.com/pmd/pmd/pull/3548)
      * [x] #3550 [ [java] Update rule CloseResource #3550 ](https://github.com/pmd/pmd/pull/3550)
      * [x] #3552 [ [java] Update rule CloneMethodReturnTypeMustMatchClassName #3552 ](https://github.com/pmd/pmd/pull/3552)
      * [x] #3553 [ [java] Update rule CloneMethodMustBePublic #3553 ](https://github.com/pmd/pmd/pull/3553)
      * [x] #3556 [ [java] Update rule ClassCastExceptionWithToArray #3556 ](https://github.com/pmd/pmd/pull/3556)
      * [x] #3591 [ [java] Update rule AvoidInstanceofChecksInCatchClause #3591 ](https://github.com/pmd/pmd/pull/3591)
      * [x] #3592 [ [java] Update rule AvoidBranchingStatementAsLastInLoop #3592 ](https://github.com/pmd/pmd/pull/3592)
      * [x] #3598 [ [java] Update rule AssignmentToNonFinalStatic #3598 ](https://github.com/pmd/pmd/pull/3598)
      * [x] #3599 [ [java] Update rule UselessOverridingMethod #3599 ](https://github.com/pmd/pmd/pull/3599)
      * [x] #3607 [ [java] Update rule LogicInversion #3607 ](https://github.com/pmd/pmd/pull/3607)
      * [x] #3608 [ [java] Update rule FinalFieldCouldBeStatic #3608 ](https://github.com/pmd/pmd/pull/3608)
      * [x] #3609 [ [java] Update rule PrimitiveWrapperInstantiation #3609 ](https://github.com/pmd/pmd/pull/3609)
      * [x] #3610 [ [java] Update rule SimpleDateFormatNeedsLocale #3610 ](https://github.com/pmd/pmd/pull/3610)
      * [x] #3611 [ [java] Update rule ProperLogger #3611 ](https://github.com/pmd/pmd/pull/3611)
      * [x] #3649 [ [java] Update rule NullAssignment #3649 ](https://github.com/pmd/pmd/pull/3649)
      * [x] #3650 [ [java] Update rule MoreThanOneLogger #3650 ](https://github.com/pmd/pmd/pull/3650)
      * [x] #3651 [ [java] Update rule MethodWithSameNameAsEnclosingClass #3651 ](https://github.com/pmd/pmd/pull/3651)
      * [x] #3652 [ [java] Update rule DoNotThrowExceptionInFinally #3652 ](https://github.com/pmd/pmd/pull/3652)
      * [x] #3653 [ [java] Update rule DoNotHardCodeSDCard #3653 ](https://github.com/pmd/pmd/pull/3653)
      * [x] #3654 [ [java] Update rule DoNotExtendJavaLangThrowable #3654 ](https://github.com/pmd/pmd/pull/3654)
      * [x] #3655 [ [java] Update rule DetachedTestCase #3655 ](https://github.com/pmd/pmd/pull/3655)
      * [x] #3658 [ [java] Update rules CallSuperFirst and CallSuperLast #3658 ](https://github.com/pmd/pmd/pull/3658)
      * [x] #3659 [ [java] Update rule BeanMembersShouldSerialize #3659 ](https://github.com/pmd/pmd/pull/3659)
      * [x] #3660 [ [java] Update rule AvoidLosingExceptionInformation #3660 ](https://github.com/pmd/pmd/pull/3660)
      * [x] #3661 [ [java] Update rule AvoidLiteralsInIfCondition #3661 ](https://github.com/pmd/pmd/pull/3661)
      * [x] #3662 [ [java] Update rules AvoidFieldNameMatching{Method,Type}Name #3662 ](https://github.com/pmd/pmd/pull/3662)
      * [x] #3663 [ [java] Update rule AvoidDuplicateLiterals #3663 ](https://github.com/pmd/pmd/pull/3663)
      * [x] #3664 [ [java] Update rule AvoidCatchingNPE #3664 ](https://github.com/pmd/pmd/pull/3664)
      * [x] #3665 [ [java] Update rule AvoidCallingFinalize #3665 ](https://github.com/pmd/pmd/pull/3665)
      * [x] #3715 [ [java] Update rule AvoidCatchingGenericException #3715 ](https://github.com/pmd/pmd/pull/3715)
      * [x] #3717 [ [java] Update rule SimplifiableTestAssertion #3717 ](https://github.com/pmd/pmd/pull/3717)
      * [x] #3718 [ [java] Update rule UnnecessaryImport #3718 ](https://github.com/pmd/pmd/pull/3718)
      * [x] #3728 [ [java] Update rule UseObjectForClearerAPI #3728 ](https://github.com/pmd/pmd/pull/3728)
      * [x] #3730 [ [java] Update rules TooManyMethods and TooManyFields #3730 ](https://github.com/pmd/pmd/pull/3730)
      * [x] #3731 [ [java] Update rule SignatureDeclareThrowsException #3731 ](https://github.com/pmd/pmd/pull/3731)
      * [x] #3733 [ [java] Update rule LoosePackageCoupling #3733 ](https://github.com/pmd/pmd/pull/3733)
      * [x] #3734 [ [java] Update rule CouplingBetweenObjects #3734 ](https://github.com/pmd/pmd/pull/3734)
      * [x] #3735 [ [java] Update rule AvoidThrowingRawExceptionTypes #3735 ](https://github.com/pmd/pmd/pull/3735)
      * [x] #3736 [ [java] Update rule AvoidThrowingNewInstanceOfSameException #3736 ](https://github.com/pmd/pmd/pull/3736)
      * [x] #3737 [ [java] Update rule AvoidDeeplyNestedIfStmts #3737 ](https://github.com/pmd/pmd/pull/3737)
      * [x] #3738 [ [java] Update rule FinalParameterInAbstractMethod #3738 ](https://github.com/pmd/pmd/pull/3738)
      * [x] #3739 [ [java] Update rule DoNotTerminateVM #3739 ](https://github.com/pmd/pmd/pull/3739)
      * [x] #4221 [ [java] Implement rule NonSerializableClass (pmd7) #4221 ](https://github.com/pmd/pmd/pull/4221)
      * [x] #4230 [ [java] New Rule InvalidJavaBean (pmd7) #4230 ](https://github.com/pmd/pmd/pull/4230)
  * Javascript
    * [x] #2362 [ [javascript] Use new javacc wrapper in JS module #2362 ](https://github.com/pmd/pmd/pull/2362)
    * [x] #2707 [ [javascript] Generic visitor for JS #2707 ](https://github.com/pmd/pmd/pull/2707)
    * [x] #2837 [ [javascript] Remove JS parser options #2837 ](https://github.com/pmd/pmd/pull/2837)
  * JSP
    * [x] #2294 [ [vf, jsp] Adapt JSP & VF modules to new javacc wrapper #2294 ](https://github.com/pmd/pmd/pull/2294)
  * Kotlin
    * [x] #419  [ [kotlin] Add support for Kotlin #419 ](https://github.com/pmd/pmd/issues/419) done
    * [x] #3808 [ [kotlin] Kotlin support #3808 ](https://github.com/pmd/pmd/pull/3808)
  * Matlab
    * [x] #2359 [ [matlab] Use new javacc wrapper script in Matlab module #2359 ](https://github.com/pmd/pmd/pull/2359)
  * ObjectiveC
    * [x] #2361 [ [objectivec] Use new javacc wrapper script in Objective C module #2361 ](https://github.com/pmd/pmd/pull/2361)
  * PLSQL
    * [x] #2369 [ [plsql] Adapt PLSQL to new javacc wrapper #2369 ](https://github.com/pmd/pmd/pull/2369)
  * Python
    * [x] #2293 [ [python] Make python use new javacc wrapper #2293 ](https://github.com/pmd/pmd/pull/2293)
  * Scala
    * [x] #3894 [ [scala] Fix build of pmd-scala-common #3894 ](https://github.com/pmd/pmd/pull/3894)
  * Swift
    * [x] #1877 [ [swift] Feature/swift rules #1877 ](https://github.com/pmd/pmd/pull/1877)
    * [x] #1882 [ [swift] UnavailableFunction Swift rule #1882 ](https://github.com/pmd/pmd/pull/1882)
  * VM
    * [x] #2289 [ [vm] Adapt VM module to the new javacc wrapper #2289 ](https://github.com/pmd/pmd/pull/2289)
  * XML
    * [x] #1800 [ [xml] Unimplement org.w3c.dom.Node from the XmlNodeWrapper #1800 ](https://github.com/pmd/pmd/pull/1800)
    * [x] #2971 [ [xml] Remove xml dom rule and parser options #2971 ](https://github.com/pmd/pmd/pull/2971)
    * [x] #3872 [ [xml] Add new XPath rule for xml (pmd7) #3872 ](https://github.com/pmd/pmd/pull/3872)

### Rule fixes that are done
These are fixed on the pmd/7.0.x branch, but not closed yet. They should be on the release notes
* [x] #342  [ [java] AccessorMethodGeneration: Name clash with another public field not properly handled #342 ](https://github.com/pmd/pmd/issues/342)
* [x] #659  [ [java] MissingBreakInSwitch - last default case does not contain a break #659 ](https://github.com/pmd/pmd/issues/659)
* [x] #755  [ [java] AccessorClassGeneration false positive for private constructors #755 ](https://github.com/pmd/pmd/issues/755)
* [x] #770  [ [java] UnusedPrivateMethod yields false positive for counter-variant arguments #770 ](https://github.com/pmd/pmd/issues/770)
* [x] #807  [ [java] AccessorMethodGeneration false positive with overloads #807 ](https://github.com/pmd/pmd/issues/807)
* [x] #833  [ [java] ForLoopCanBeForeach should consider iterating on this #833 ](https://github.com/pmd/pmd/issues/833)
* [x] #1005 [ [java] CloneMethodMustImplementCloneable triggers for interfaces #1005 ](https://github.com/pmd/pmd/issues/1005)
* [x] #1014 [ [java] LawOfDemeter: False positive with lambda expression #1014 ](https://github.com/pmd/pmd/issues/1014)
* [x] #1189 [ [java] UnusedPrivateMethod false positive from inner class via external class #1189 ](https://github.com/pmd/pmd/issues/1189)
* [x] #1208 [ [java] PrematureDeclaration rule false-positive on variable declared to measure time #1208 ](https://github.com/pmd/pmd/issues/1208)
* [x] #1212 [ [java] Don't raise JUnitTestContainsTooManyAsserts on JUnit 5's assertAll #1212 ](https://github.com/pmd/pmd/issues/1212)
* [x] #1224 [ [java] InefficientEmptyStringCheck false negative in anonymous class #1224 ](https://github.com/pmd/pmd/issues/1224)
* [x] #1422 [ [java] JUnitTestsShouldIncludeAssert false positive with inherited @Rule field #1422 ](https://github.com/pmd/pmd/issues/1422)
* [x] #1429 [ [java] PrematureDeclaration as result of method call (false positive) #1429 ](https://github.com/pmd/pmd/issues/1429)
* [x] #1565 [ [java] JUnitAssertionsShouldIncludeMessage false positive with AssertJ #1565 ](https://github.com/pmd/pmd/issues/1565)
* [x] #1605 [ [java] LawOfDemeter: False positive for standard UTF-8 charset name #1605 ](https://github.com/pmd/pmd/issues/1605)
* [x] #1669 [ [java] NullAssignment - FP with ternay and null as constructor argument #1669 ](https://github.com/pmd/pmd/issues/1669)
* [x] #1673 [ [java] UselessParentheses false positive with conditional operator #1673 ](https://github.com/pmd/pmd/issues/1673)
* [x] #1747 [ [java] PreserveStackTrace false-positive #1747 ](https://github.com/pmd/pmd/issues/1747)
* [x] #1790 [ [java] UnnecessaryFullyQualifiedName false positive with enum constant #1790 ](https://github.com/pmd/pmd/issues/1790)
* [x] #1899 [ [java] Recognize @SuppressWarnings("fallthrough") for MissingBreakInSwitch #1899 ](https://github.com/pmd/pmd/issues/1899)
* [x] #1918 [ [java] UselessParentheses false positive with boolean operators #1918 ](https://github.com/pmd/pmd/issues/1918)
* [x] #1969 [ [java] MissingOverride false-positive triggered by package-private method overwritten in another package by extending class. #1969 ](https://github.com/pmd/pmd/issues/1969)
* [x] #1998 [ [java] AccessorClassGeneration false-negative: subclass calls private constructor #1998 ](https://github.com/pmd/pmd/issues/1998)
* [x] #2130 [ [java] UnusedLocalVariable: false-negative with array #2130 ](https://github.com/pmd/pmd/issues/2130)
* [x] #2134 [ [java] PreserveStackTrace not handling Throwable.addSuppressed(...) #2134 ](https://github.com/pmd/pmd/issues/2134)
* [x] #2147 [ [java] JUnitTestsShouldIncludeAssert - false positives with lambdas and static methods #2147 ](https://github.com/pmd/pmd/issues/2147)
* [x] #2175 [ [java] LawOfDemeter: False positive for chained methods with generic method call #2175 ](https://github.com/pmd/pmd/issues/2175)
* [x] #2179 [ [java] LawOfDemeter: False positive with static property access - should treat class-level property as global object, not dot-accessed property #2179 ](https://github.com/pmd/pmd/issues/2179)
* [x] #2180 [ [java] LawOfDemeter: False positive with Thread and ThreadLocalRandom #2180 ](https://github.com/pmd/pmd/issues/2180)
* [x] #2182 [ [java] LawOfDemeter: False positive with package-private access #2182 ](https://github.com/pmd/pmd/issues/2182)
* [x] #2188 [ [java] LawOfDemeter: False positive with fields assigned to local vars #2188 ](https://github.com/pmd/pmd/issues/2188)
* [x] #2299 [ [java] UnnecessaryFullyQualifiedName false positive with similar package name #2299 ](https://github.com/pmd/pmd/issues/2299)
* [x] #2320 [ [java] NullAssignment - FP with ternary and null as method argument #2320 ](https://github.com/pmd/pmd/issues/2320)
* [x] #2391 [ [java] UseDiamondOperator FP when expected type and constructed type have a different parameterization #2391 ](https://github.com/pmd/pmd/issues/2391)
* [x] #2464 [ [java] LooseCoupling must ignore class literals: ArrayList.class #2464 ](https://github.com/pmd/pmd/issues/2464)
* [x] #2528 [ [java] MethodNamingConventions - JUnit 5 method naming not support ParameterizedTest #2528 ](https://github.com/pmd/pmd/issues/2528)
* [x] #2532 [ [java] AvoidDecimalLiteralsInBigDecimalConstructor can not detect the case new BigDecimal(Expression) #2532 ](https://github.com/pmd/pmd/issues/2532)
* [x] #2536 [ [java] ClassWithOnlyPrivateConstructorsShouldBeFinal can't detect inner class #2536 ](https://github.com/pmd/pmd/issues/2536)
* [x] #2537 [ [java] DontCallThreadRun can't detect the case that call run() in this.run() #2537 ](https://github.com/pmd/pmd/issues/2537)
* [x] #2538 [ [java] DontCallThreadRun can't detect the case that call run() in foo.bar.run() #2538 ](https://github.com/pmd/pmd/issues/2538)
* [x] #2542 [ [java] UseCollectionIsEmpty can not detect the case foo.bar().size() #2542 ](https://github.com/pmd/pmd/issues/2542)
* [x] #2577 [ [java] UseNotifyAllInsteadOfNotify falsely detect a special case with argument: foo.notify(bar) #2577 ](https://github.com/pmd/pmd/issues/2577)
* [x] #2579 [ [java] MissingBreakInSwitch detects the lack of break in the last case #2579 ](https://github.com/pmd/pmd/issues/2579)
* [x] #2587 [ [java] AvoidArrayLoops could also check for list copy through iterated List.add() #2587 ](https://github.com/pmd/pmd/issues/2587)
* [x] #2650 [ [java] UseTryWithResources false positive when AutoCloseable helper used #2650 ](https://github.com/pmd/pmd/issues/2650)
* [x] #2712 [ [java] AssertJ SimplifyStartsWith false-positive #2712 ](https://github.com/pmd/pmd/issues/2712)
* [x] #2739 [ [java] UselessParentheses false positive for string concatenation #2739 ](https://github.com/pmd/pmd/issues/2739)
* [x] #2748 [ [java] UnnecessaryCast false positive with unchecked cast #2748 ](https://github.com/pmd/pmd/issues/2748)
* [x] #2796 [ [java] UnusedAssignment false positive with call chains #2796 ](https://github.com/pmd/pmd/issues/2796)
* [x] #2797 [ [java] MissingOverride long-standing issues #2797 ](https://github.com/pmd/pmd/issues/2797)
* [x] #2806 [ [java] SwitchStmtsShouldHaveDefault false-positive with Java 14 switch non-fallthrough branches #2806 ](https://github.com/pmd/pmd/issues/2806)
* [x] #2822 [ [java] LooseCoupling rule: Extend to cover user defined implementations and interfaces #2822 ](https://github.com/pmd/pmd/issues/2822)
* [x] #2843 [ [java] Fix UnusedAssignment FP with field accesses #2843 ](https://github.com/pmd/pmd/pull/2843)
* [x] #2880 [ [java] CompareObjectsWithEquals - false negative with type res #2880 ](https://github.com/pmd/pmd/issues/2880)
* [x] #2882 [ [java] UseTryWithResources - false negative for explicit close #2882 ](https://github.com/pmd/pmd/issues/2882)
* [x] #2883 [ [java] JUnitAssertionsShouldIncludeMessage false positive with method call #2883 ](https://github.com/pmd/pmd/issues/2883)
* [x] #2890 [ [java] UnusedPrivateMethod false positive with generics #2890 ](https://github.com/pmd/pmd/issues/2890)
* [x] #2893 [ [java] Remove special cases from rule EmptyCatchBlock #2893 ](https://github.com/pmd/pmd/issues/2893)
* [x] #2894 [ [java] Improve MissingBreakInSwitch #2894 ](https://github.com/pmd/pmd/issues/2894)
* [x] #2946 [ [java] SwitchStmtsShouldHaveDefault false positive on enum inside enums #2946 ](https://github.com/pmd/pmd/issues/2946)
* [x] #3071 [ [java] BrokenNullCheck FP with PMD 6.30.0 #3071 ](https://github.com/pmd/pmd/issues/3071)
* [x] #3087 [ [java] UnnecessaryBooleanAssertion overlaps with SimplifiableTestAssertion #3087 ](https://github.com/pmd/pmd/issues/3087)
* [x] #3100 [ [java] UseCorrectExceptionLogging FP in 6.31.0 #3100 ](https://github.com/pmd/pmd/issues/3100)
* [x] #3173 [ [java] UseProperClassLoader false positive #3173 ](https://github.com/pmd/pmd/issues/3173)
* [x] #3195 [ [java] Improve rule UnnecessaryReturn to detect more cases #3195 ](https://github.com/pmd/pmd/pull/3195)
* [x] #3218 [ [java] Generalize UnnecessaryCast to flag all unnecessary casts #3218 ](https://github.com/pmd/pmd/issues/3218)
* [x] #3221 [ [java] PrematureDeclaration false positive for unused variables #3221 ](https://github.com/pmd/pmd/issues/3221)
* [x] #3238 [ [java] Improve ExprContext, fix FNs of UnnecessaryCast #3238 ](https://github.com/pmd/pmd/pull/3238)
* [x] #3351 [ [java] ConstructorCallsOverridableMethod ignores abstract methods #3351 ](https://github.com/pmd/pmd/issues/3351)
* [x] #3400 [ [java] AvoidUsingOctalValues FN with underscores #3400 ](https://github.com/pmd/pmd/issues/3400)
* [x] #3486 [ [java] InsufficientStringBufferDeclaration: Fix NPE #3486 ](https://github.com/pmd/pmd/pull/3486)
* [x] #3500 [ [java] UnnecessaryBoxing - check for Integer.valueOf(String) calls #3500 ](https://github.com/pmd/pmd/pull/3500)
* [x] #3668 [ [java] ClassWithOnlyPrivateConstructorsShouldBeFinal - fix FP with inner private classes #3668 ](https://github.com/pmd/pmd/pull/3668)
* [x] #3672 [ [java] LooseCoupling - fix false positive with generics #3672 ](https://github.com/pmd/pmd/pull/3672)
* [x] #3675 [ [java] MissingOverride - fix false positive with mixing type vars #3675 ](https://github.com/pmd/pmd/pull/3675)
* [x] #3754 [ [java] SingularField false positive with read in while condition #3754 ](https://github.com/pmd/pmd/issues/3754)
* [x] #3756 [ [java] Fix #3754 singularfield fp #3756 ](https://github.com/pmd/pmd/pull/3756)
* [x] #3786 [ [java] SimplifyBooleanReturns should consider operator precedence #3786 ](https://github.com/pmd/pmd/issues/3786)
* [x] #3795 [ [java] Fix #3786 - make SimplifyBooleanReturns consider parentheses. #3795 ](https://github.com/pmd/pmd/pull/3795)

### Almost done

* Core
  * `in:pmd-internals`
    * [ ] #881  [ [all] Breaking API changes for 7.0.0 #881 ](https://github.com/pmd/pmd/issues/881)
      - done once PR [ [core] Remove deprecated classes/methods (finish #881) #4342 ](https://github.com/pmd/pmd/pull/4342) is merged

### Open PRs
* `in:cli`
  * [ ] #4235 [ [core,cli] Move some tests into pmd-cli #4235 ](https://github.com/pmd/pmd/pull/4235)
* `in:testing`
  * [ ] #4155 [ Migrate to JUnit5 - Part 3 #4155 ](https://github.com/pmd/pmd/pull/4155)
* `in:pmd-internals`
  * [ ] #4342 [ [core] Remove deprecated classes/methods (finish #881) #4342 ](https://github.com/pmd/pmd/pull/4342)
* unlabelled
  * [ ] #4060 [ [core] Language lifecycle #4060 ](https://github.com/pmd/pmd/pull/4060)

### Blocking issues for PMD 7
These are the issues, that should really be done before the PMD 7 release...

* stuff, that is almost done (because we have an open PR for it)
  * `in:testing`
    * [ ] #3797 [ [all] Use JUnit5 #3797 ](https://github.com/pmd/pmd/issues/3797)
      * PR: [ Migrate to JUnit5 - Part 3 #4155 ](https://github.com/pmd/pmd/pull/4155)
  * General Language Plugin Support
    * [ ] #2518 [ [core] Language properties #2518 ](https://github.com/pmd/pmd/issues/2518)
      * PR: [ [core] Language lifecycle #4060 ](https://github.com/pmd/pmd/pull/4060)
    * [ ] #3782 [ [core] Language lifecycle #3782 ](https://github.com/pmd/pmd/issues/3782)
      * PR: [ [core] Language lifecycle #4060 ](https://github.com/pmd/pmd/pull/4060)
* cleanup stuff (remove deprecated API, promote experimental api, DeprecatedUntil700)
  * `in:pmd-internals`
    * [ ] #1027 [ [core] Apply the new PropertyDescriptor<Pattern> type where applicable #1027 ](https://github.com/pmd/pmd/issues/1027)
  * `in:ruleset-xml`
    * [ ] #4313 [ [core] Remove support for <lang>-<ruleset> hyphen notation for ruleset references #4313](https://github.com/pmd/pmd/issues/4313)
    * [ ] #4314 [ [core] Deprecate/Remove ruleset compatibility filter (RuleSetFactoryCompatibility) and CLI option --no-ruleset-compatibility #4314 ](https://github.com/pmd/pmd/issues/4314)
  * `in:testing`
    * [ ] #2435 [ [test] Remove duplicated Dummy language module #2435 ](https://github.com/pmd/pmd/issues/2435)
  * Property API
    * [ ] #4301 [ [core] Remove deprecated property concrete classes #4301 ](https://github.com/pmd/pmd/issues/4301)
    * [ ] #4312 [ [core] Remove unnecessary property color and system property pmd.color in TextColorRenderer #4312 ](https://github.com/pmd/pmd/issues/4312)
  * ANTLR Support
    * [ ] #2500 [ [core] Clarify API for Antlr based languages #2500 ](https://github.com/pmd/pmd/issues/2500)
      * maybe just make sure to document the limitations (see the open kotlin tasks)
  * Rule API
    * [ ] #3917 [ [core] Consolidate nspmd.lang.rule package #3917 ](https://github.com/pmd/pmd/issues/3917)
  * Renderer and Reporting and Violation API
    * [ ] #3903 [ [core] Consolidate reporting package #3903 ](https://github.com/pmd/pmd/issues/3903)
  * `in:xpath`
    * [ ] #4309 [ [core] Cleanups in XPath area #4309 ](https://github.com/pmd/pmd/issues/4309)
  * unlabelled
    * [ ] #3905 [ [core] Stabilize tree export API #3905 ](https://github.com/pmd/pmd/issues/3905)
    * [ ] #4348 [ [core] Consolidate @InternalApi classes #4348 ](https://github.com/pmd/pmd/issues/4348)
    * [ ] #4349 [ [core] Cleanup remaining experimental and deprecated API #4349 ](https://github.com/pmd/pmd/issues/4349)
* language specific
  * Apex
    * `in:grammer`
      * [ ] #3766 [ [apex] Replace Jorje with fully open source front-end #3766 ](https://github.com/pmd/pmd/issues/3766)
        * almost done
        * PMD7 wouldn't depend anymore on jorje (smaller footprint, etc.)
  * Java
    * `in:ast`
      * [ ] #1307 [ [java] AccessNode API changes #1307 ](https://github.com/pmd/pmd/issues/1307)
      * [ ] #3751 [ [java] Rename some node types #3751 ](https://github.com/pmd/pmd/issues/3751)
      * [ ] #4317 [ [java] Some AST nodes should not be TypeNodes #4317 ](https://github.com/pmd/pmd/issues/4317)
* `in:documentation`
  * User Documentation
    * [ ] #3123 [ [doc] Differences in rules in pmd 7 vs pmd 6 #3123 ](https://github.com/pmd/pmd/issues/3123)
    * [ ] #4294 [ [doc] Migration Guide for upgrading PMD 6 --> 7 #4294 ](https://github.com/pmd/pmd/issues/4294)
    * [ ] #4307 [ Update PMD 7 Logo on various places #4307 ](https://github.com/pmd/pmd/issues/4307)
  * Developer Documentation
    * [ ] #995  [ [doc] Document API evolution principles as ADR #995 ](https://github.com/pmd/pmd/issues/995)
    * [ ] #2501 [ [doc] Verify ANTLR Documentation #2501 ](https://github.com/pmd/pmd/issues/2501)
    * [ ] #2511 [ [doc] Review guides for writing java/xpath rules for correctness with PMD 7 #2511 ](https://github.com/pmd/pmd/issues/2511)
    * [ ] #3175 [ [doc] Document language module features #3175 ](https://github.com/pmd/pmd/issues/3175)
    * [ ] #4303 [ [doc] Document new property framework #4303 ](https://github.com/pmd/pmd/issues/4303)
    * [ ] #4308 [ [doc] Document XPath API @NoAttribute and @DeprecatedAttribute #4308 ](https://github.com/pmd/pmd/issues/4308)
    * [ ] #4319 [ [doc] Document TypeRes API and Symbols API #4319 ](https://github.com/pmd/pmd/issues/4319)

### Small stuff
* API / Core
  * `in:grammar`
    * [ ] #4065 [ [core] Rename TokenMgrError to LexException #4065 ](https://github.com/pmd/pmd/issues/4065)
      * it's small
      * it can be considered as cleanup


### Open
* API / Core
  * `in:autofixes`
    * [ ] #693  [ [core] Autofixes feature development #693 ](https://github.com/pmd/pmd/issues/693)
  * `in:ast`
    * [ ] #1786 [ [core] Generate visitor delegation logic #1786 ](https://github.com/pmd/pmd/issues/1786)
    * [ ] #4318 [ [core] Remove Node::getImage usages #4318 ](https://github.com/pmd/pmd/issues/4318)
    * [ ] #4322 [ [core] Language-agnostic comment handling #4322 ](https://github.com/pmd/pmd/issues/4322)
  * `in:cli`
    * [ ] #1763 [ [core] CPD: supporting regular expression for "--exclude" option #1763 ](https://github.com/pmd/pmd/issues/1763)
    * [ ] #1995 [ [core] PMD should display number of rules violated or errors found #1995 ](https://github.com/pmd/pmd/issues/1995)
    * [ ] #2087 [ [core] Allow to specify command line options via properties file #2087 ](https://github.com/pmd/pmd/issues/2087)
    * [ ] #2947 [ [core] Language properties CLI surface syntax #2947 ](https://github.com/pmd/pmd/issues/2947)
    * [ ] #3913 [ [cli] Disable progress bar when running in non-interactive mode #3913 ](https://github.com/pmd/pmd/issues/3913)
    * [ ] #4069 [ [core] --short-names option is broken in PMD 7 #4069 ](https://github.com/pmd/pmd/issues/4069)
  * `in:cpd`
    * [ ] #3919 [ [core,cpd] Merge CPD and PMD language #3919 ](https://github.com/pmd/pmd/issues/3919)
    * [ ] #4323 [ [core] Refactor CPD integration #4323 ](https://github.com/pmd/pmd/issues/4323)
  * `in:grammar`
    * [ ] #292  [ [core] Support configurable tabsize for AST node position in reports #292 ](https://github.com/pmd/pmd/issues/292)
  * `in:pmd-internals`
    * [ ] #461  [ [xml] Please externalize the mapping of file extensions to languages as preference file #461 ](https://github.com/pmd/pmd/issues/461)
  * `in:ruleset-xml`
    * [ ] #2227 [ [core] Format of message attribute should be checked early #2227 ](https://github.com/pmd/pmd/issues/2227)
    * [ ] #3868 [ [core] Simplify and improve rule configuration validation #3868 ](https://github.com/pmd/pmd/issues/3868)
    * [ ] #4315 [ [core] Implement new ruleset schema #4315 ](https://github.com/pmd/pmd/issues/4315)
    * [ ] #4330 [ [core] Implement strict ruleset parsing #4330 ](https://github.com/pmd/pmd/issues/4330)
    * [ ] #4331 [ [core] Support sharing properties across mutliple rules #4331 ](https://github.com/pmd/pmd/issues/4331)
  * `in:testing`
    * [ ] #1473 [ [test] Rule tests don't handle Rule configuration errors #1473 ](https://github.com/pmd/pmd/issues/1473)
    * [ ] #3131 [ [core] Support multiple files in rule tests #3131 ](https://github.com/pmd/pmd/issues/3131)
  * Property API
    * [ ] #1204 [ [core] Allow numeric properties to be within an unbounded range #1204 ](https://github.com/pmd/pmd/issues/1204)
    * [ ] #3869 [ [core] Turn PropertySource into PropertyBundle #3869 ](https://github.com/pmd/pmd/issues/3869)
    * [ ] #4302 [ [core] Migrate Property Framework API to Java 8 #4302 ](https://github.com/pmd/pmd/issues/4302)
    * [ ] #4304 [ [core] Implement blank properties #4304 ](https://github.com/pmd/pmd/issues/4304)
    * [ ] #4305 [ [core] New property syntax in XML #4305 ](https://github.com/pmd/pmd/issues/4305)
    * [ ] #4306 [ [core] Add additional property value validations #4306 ](https://github.com/pmd/pmd/issues/4306)
  * Rule API
    * [ ] #3920 [ [core] Support global rules that report at the end of analysis #3920 ](https://github.com/pmd/pmd/issues/3920)
    * [ ] #4321 [ [core] Rule API refactoring #4321 ](https://github.com/pmd/pmd/issues/4321)
    * [ ] #4327 [ [core] Reduce priority levels and add confidence value #4327 ](https://github.com/pmd/pmd/issues/4327)
  * Error Handling and Reporting
    * [ ] #3761 [ [core] Error handling in PMD 7 #3761 ](https://github.com/pmd/pmd/issues/3761)
    * [ ] #3816 [ [core] Error reporting vs logging #3816 ](https://github.com/pmd/pmd/issues/3816)
    * [ ] #3901 [ [core] Remove config errors #3901 ](https://github.com/pmd/pmd/issues/3901)
    * [ ] #3923 [ [core] Error reporting implementation #3923 ](https://github.com/pmd/pmd/issues/3923)
  * Renderer and Reporting and Violation API
    * [ ] #648  [ [core] Warn on unneeded suppression #648 ](https://github.com/pmd/pmd/issues/648)
    * [ ] #3753 [ [core] Enhancements to Renderer API #3753 ](https://github.com/pmd/pmd/issues/3753)
    * [ ] #3904 [ [core] Make renderers have access to the context of violations #3904 ](https://github.com/pmd/pmd/issues/3904)
  * General Language Plugin Support
    * [ ] #120  [ [core] Language file filter not applied when a command line spec contains … #120 ](https://github.com/pmd/pmd/pull/120)
    * [ ] #3779 [ [core] Stop falling back on Java when language is unknown #3779 ](https://github.com/pmd/pmd/issues/3779)
    * [ ] #4120 [ [core] Explicitly name all language versions #4120 ](https://github.com/pmd/pmd/issues/4120)
  * unlabelled
    * [ ] #237  [ [core] RFC: Analyzing embedded snippets from other languages #237 ](https://github.com/pmd/pmd/issues/237)
    * [ ] #494  [ [core] Adopt JApiCmp to enforce control over API changes #494 ](https://github.com/pmd/pmd/issues/494)
    * [ ] #1540 [ [pom] Maven POM Rules don't check files named "pom.xml" #1540 ](https://github.com/pmd/pmd/issues/1540)
    * [ ] #2163 [ [core] Classloader not being closed after PMD run #2163 ](https://github.com/pmd/pmd/issues/2163)
    * [ ] #2873 [ [core] Utility classes in pmd 7 #2873 ](https://github.com/pmd/pmd/issues/2873)
* `in:documentation`
  * User Documentation
    * [ ] #893  [ [doc] Improve documentation for Suppression #893 ](https://github.com/pmd/pmd/issues/893)
    * [ ] #2506 [ [doc] Improve Landing Page pmd.github.io #2506 ](https://github.com/pmd/pmd/issues/2506)
    * [ ] #2507 [ [doc] Improve our index for newcomers #2507 ](https://github.com/pmd/pmd/issues/2507)
    * [ ] #2508 [ [doc] Create a Getting started series to replace the getting-started panel #2508 ](https://github.com/pmd/pmd/issues/2508)
    * [ ] #2509 [ [doc] Create/rework FAQ page #2509 ](https://github.com/pmd/pmd/issues/2509)
    * [ ] #2516 [ [doc] Using the benchmarking feature of PMD #2516 ](https://github.com/pmd/pmd/issues/2516)
    * [ ] #4216 [ [plsql] Document DBURI data source possibility #4216 ](https://github.com/pmd/pmd/issues/4216)
    * [ ] #4292 [ [doc] Update Project Documentation #4292 ](https://github.com/pmd/pmd/issues/4292)
    * [ ] #4293 [ [doc] Short project history #4293 ](https://github.com/pmd/pmd/issues/4293)
  * Developer Documentation
    * [ ] #906  [ [doc] Provide step-by-step guides to enhance PMD #906 ](https://github.com/pmd/pmd/issues/906)
    * [ ] #2433 [ [doc] Further (java)doc improvements #2433 ](https://github.com/pmd/pmd/issues/2433)
    * [ ] #2492 [ [doc] Promote wiki pages to standard doc pages #2492 ](https://github.com/pmd/pmd/issues/2492)
    * [ ] #2510 [ [doc] Rework rule guidelines #2510 ](https://github.com/pmd/pmd/issues/2510)
    * [ ] #2512 [ [doc] Review documentation for features and usage of the designer for correctness with PMD 7 #2512 ](https://github.com/pmd/pmd/issues/2512)
    * [ ] #2517 [ [doc] Provide a high-level overview of PMD's building blocks #2517 ](https://github.com/pmd/pmd/issues/2517)
    * [ ] #4324 [ [doc] Update roadmap document #4324 ](https://github.com/pmd/pmd/issues/4324)
    * [ ] #4347 [ [doc] Document usage of checker-qual @Nullable as ADR #4347 ](https://github.com/pmd/pmd/issues/4347)
  * General Doc Improvements
    * [ ] #2503 [ [doc] Integrate plantuml into doc generation #2503 ](https://github.com/pmd/pmd/issues/2503)
    * [ ] #2513 [ [doc] Merge CI integrations into Other tools / integrations #2513 ](https://github.com/pmd/pmd/issues/2513)
    * [ ] #2515 [ [doc] Update the Writing Documentation page itself #2515 ](https://github.com/pmd/pmd/issues/2515)
  * Rule Documentation
    * [ ] #1335 [ [core] questions for getting all ruleset #1335 ](https://github.com/pmd/pmd/issues/1335)
    * [ ] #1765 [ [java] Add references to CWE issues on applicable rules #1765 ](https://github.com/pmd/pmd/issues/1765)
    * [ ] #4288 [ [java] Document that CallSuperFirst/CallSuperLast are Android specific #4288 ](https://github.com/pmd/pmd/issues/4288)
    * [ ] #4295 [ [doc] Generate a complete rule catalog in a machine-readable format #4295 ](https://github.com/pmd/pmd/issues/4295)
    * [ ] #4296 [ [doc] Create a simple online Ruleset Editor #4296 ](https://github.com/pmd/pmd/issues/4296)
    * [ ] #4297 [ [doc] Produce example configs for rule properties #4297 ](https://github.com/pmd/pmd/issues/4297)
    * [ ] #4298 [ [doc] Improve rule index #4298 ](https://github.com/pmd/pmd/issues/4298)
    * [ ] #4299 [ [doc] Provide use-case based default rulesets #4299 ](https://github.com/pmd/pmd/issues/4299)
* `in:xpath`
  * [ ] #1170 [ [core] Make boolean XPath attributes accessible with their prefix #1170 ](https://github.com/pmd/pmd/issues/1170)
  * [ ] #1676 [ [core] Select XPath version in violationSuppressXPath #1676 ](https://github.com/pmd/pmd/issues/1676)
  * [ ] #1787 [ [core] Match abstract types in XPath queries #1787 ](https://github.com/pmd/pmd/issues/1787)
  * [ ] #2217 [ [core] Generate XSD for attributes and elements exposed through XPath #2217 ](https://github.com/pmd/pmd/issues/2217)
  * [ ] #4338 [ [xpath] Custom XPath attributes for ANTLR based languages #4338 ](https://github.com/pmd/pmd/issues/4338)
* Miscellaneous
  * [ ] #4310 [ Minor license switch: From "BSD-style" to standard BSD-3-Clause #4310 ](https://github.com/pmd/pmd/issues/4310)
  * [ ] #4328 [ [ci] Improve Github Actions workflow #4328 ](https://github.com/pmd/pmd/issues/4328)
* Languages
  * Apex
    * `in:ast`
      * [ ] #4311 [ [apex] AST cleanups #4311 ](https://github.com/pmd/pmd/issues/4311)
    * Rule Changes
      * [ ] #2128 [ [apex] Merge NCSS count rules for Apex #2128 ](https://github.com/pmd/pmd/issues/2128)
      * [ ] #2717 [ [apex] Fix False Negatives with Salesforce-specific Dataflow/Multifile #2717 ](https://github.com/pmd/pmd/issues/2717)
  * Java
    * `in:cli`
      * [ ] #3914 [ [java] Make "unresolved symbol" semantic warnings trace or debug logs #3914 ](https://github.com/pmd/pmd/issues/3914)
    * `in:symbol-table`
      * [ ] #1548 [ [java] Instantiation rules cannot tell apart java.lang primitive wrappers and same named classes #1548 ](https://github.com/pmd/pmd/issues/1548)
      * [ ] #1780 [ [java] Error while processing class when super constructor is called from static inner class #1780 ](https://github.com/pmd/pmd/issues/1780)
      * [ ] #4316 [ [java] Expose permitted subclasses in symbol API #4316 ](https://github.com/pmd/pmd/issues/4316)
      * [ ] #4334 [ [java] Symbol API Annotation support completeness #4334 ](https://github.com/pmd/pmd/issues/4334)
      * [ ] #4335 [ [java] Symbol API language completeness #4335 ](https://github.com/pmd/pmd/issues/4335)
    * `in:type-resolution`
      * [ ] #913  [ [java] Incorrect type resolution with classes having the same name #913 ](https://github.com/pmd/pmd/issues/913)
      * [ ] #2743 [ [java] False positive violation of SwitchStmtsShouldHaveDefault when using local variable inference #2743 ](https://github.com/pmd/pmd/issues/2743)
      * [ ] #3083 [ [java] False positive for rule UnnecessaryFullyQualifiedName: Shadowed static method import not handled #3083 ](https://github.com/pmd/pmd/issues/3083)
      * [ ] #3119 [ [java] Better Lombok support #3119 ](https://github.com/pmd/pmd/issues/3119)
      * [ ] #3646 [ [java] Type resolution error with deeply nested lambda #3646 ](https://github.com/pmd/pmd/issues/3646)
    * Violation Suppressing
      * [ ] #1900 [ [java] Full @SuppressWarnings support #1900 ](https://github.com/pmd/pmd/issues/1900)
      * [ ] #2996 [ [java] CommentSize rule violation is not suppressed at method level #2996 ](https://github.com/pmd/pmd/issues/2996)
    * New Rule Suggestions
      * [ ] #1034 [ [java] New rules around Optional usage for Java 8+ #1034 ](https://github.com/pmd/pmd/issues/1034)
      * [ ] #2023 [ [java] Lossy conversion needs to be flagged in Java code #2023 ](https://github.com/pmd/pmd/issues/2023)
      * [ ] #2849 [ [java] Missing @FunctionalInterface #2849 ](https://github.com/pmd/pmd/issues/2849)
      * [ ] #2926 [ [java] Replace UseConcurrentHashMap with UseConcurrentCollection #2926 ](https://github.com/pmd/pmd/issues/2926)
      * [ ] #3216 [ [java] New rule: UnnecessaryVarargsArrayCreation #3216 ](https://github.com/pmd/pmd/issues/3216)
      * [ ] #3228 [ [java] Replace FieldDeclarationsShouldBeAtStartOfClass with GroupInitializationLogic #3228 ](https://github.com/pmd/pmd/issues/3228)
      * [ ] #3776 [ [java] New rule: AssertStatementWithSideEffect #3776 ](https://github.com/pmd/pmd/issues/3776)
    * Rule Improvements
      * [ ] #2197 [ [java] Make SystemPrintln configurable #2197 ](https://github.com/pmd/pmd/issues/2197)
      * [ ] #3122 [ [java] LocalVariableCouldBeFinal should consider blank local variables #3122 ](https://github.com/pmd/pmd/issues/3122)
      * [ ] #3124 [ [java] UnnecessaryLocalBeforeReturn - remove property statementOrderMatters #3124 ](https://github.com/pmd/pmd/issues/3124)
      * [ ] #3192 [ [java] Improve UseArraysAsList #3192 ](https://github.com/pmd/pmd/issues/3192)
      * [ ] #3212 [ [java] Enhance UseStandardCharsets to flag some constructors of IO-related classes #3212 ](https://github.com/pmd/pmd/issues/3212)
      * [ ] #3219 [ [java] Make UnnecessaryCast check casts in invocation contexts #3219 ](https://github.com/pmd/pmd/issues/3219)
      * [ ] #3353 [ [java] UseDiamondOperator misses a few reports where diamond could be used #3353 ](https://github.com/pmd/pmd/issues/3353)
      * [ ] #3362 [ [java] MissingBreakInSwitch should consider switch expressions #3362 ](https://github.com/pmd/pmd/issues/3362)
      * [ ] #3748 [ [java] Make UnnecessaryImport handle unresolved static imports more gracefully #3748 ](https://github.com/pmd/pmd/issues/3748)
      * [ ] #4289 [ [java] Improve ForLoopCanBeForeach to use StablePathMatcher #4289 ](https://github.com/pmd/pmd/issues/4289)
      * [ ] #4290 [ [java] Improve UseStringBufferForStringAppends to report on variable declaration #4290 ](https://github.com/pmd/pmd/issues/4290)
    * Rule Mergers and Renamings
      * [ ] #2892 [ [java] Merge AccessorClassGeneration and AccessorMethodGeneration #2892 ](https://github.com/pmd/pmd/issues/2892)
      * [ ] #2972 [ [java] Merge unused declaration rules #2972 ](https://github.com/pmd/pmd/issues/2972)
      * [ ] #2974 [ [java] Merge rules about protected in final class #2974 ](https://github.com/pmd/pmd/issues/2974)
      * [ ] #3273 [ [java] Rename rule UseDiamondOperator to UnnecessaryTypeArguments #3273 ](https://github.com/pmd/pmd/issues/3273)
      * [ ] #3459 [ [java] Rename rule SimplifyConditional #3459 ](https://github.com/pmd/pmd/issues/3459)
      * [ ] #4286 [ [java] Rename rule SwitchStmtsShouldHaveDefault to NonExhaustiveSwitchStatement #4286 ](https://github.com/pmd/pmd/issues/4286)
      * [ ] #4287 [ [java] Rename rule MethodArgumentCouldBeFinal to FormalParameterCouldBeFinal #4287 ](https://github.com/pmd/pmd/issues/4287)
    * Rule Deprecations - to be done on pmd6...
      * [ ] #3217 [ [java] Deprecate rule UseVarargs #3217 ](https://github.com/pmd/pmd/issues/3217) - on pmd6
      * [ ] #3295 [ [java] Deprecate AvoidDeeplyNestedIfStmts #3295 ](https://github.com/pmd/pmd/issues/3295) - on pmd6
      * [ ] #3741 [ [java] Deprecate UseObjectForClearerAPI #3741 ](https://github.com/pmd/pmd/issues/3741) - on pmd6
    * unlabelled
      * [ ] #730  [ [java] Single Line Warnings #730 ](https://github.com/pmd/pmd/issues/730)
      * [ ] #4325 [ [java] Add Javadoc parsing #4325 ](https://github.com/pmd/pmd/issues/4325)
  * PHP
    * [ ] #2592 [ [php] Deprecate language module? #2592 ](https://github.com/pmd/pmd/issues/2592)
  * PLSQL
    * `in:grammar`
      * [ ] #1500 [ [plsql] Rework grammar for better maintainability #1500 ](https://github.com/pmd/pmd/issues/1500)
    * unlabelled
      * [ ] #4326 [ [plsql] Merge NCSS count rules for PL/SQL #4326 ](https://github.com/pmd/pmd/issues/4326)
  * Kotlin
    * [ ] #4337 [ [kotlin] Improve Kotlin AST #4337 ](https://github.com/pmd/pmd/issues/4337)
    * [ ] #4339 [ [kotlin] Support symbol table and type resolution #4339 ](https://github.com/pmd/pmd/issues/4339)
  * Scala
    * [ ] #4105 [ [scala] Scala is currently exported as both a CPD and PMD language, but has no PMD rules #4105 ](https://github.com/pmd/pmd/issues/4105)

### Issues in projects outside pmd/pmd
* [pmd/pmd.github.io](https://github.com/pmd/pmd.github.io)
  * Branch: `pmd7`
* [pmd/designer](https://github.com/pmd/designer)
  * Branch: `compat-7.0` 
  * #43 [Update PMD 7 Logo in the Designer #43](https://github.com/pmd/pmd-designer/issues/43)
* [pmd/pmd-eclipse-plugin](https://github.com/pmd/pmd-eclipse-plugin)
  * Branch: no branch yet :question:
  * #122 [Update PMD 7 Logo in eclipse pmd plugin #122](https://github.com/pmd/pmd-eclipse-plugin/issues/122)
* [pmd/pmd-examples](https://github.com/pmd/pmd-examples)
  * Branch: no branch yet :question:
* [apache/maven-pmd-plugin](https://github.com/apache/maven-pmd-plugin)
  * Branch: `pmd7`

## Notes

* doc: architecture decision - checker-qual, when to use `@Nullable`, when to use `Optional`.
  * -> [ [doc] Document usage of checker-qual @Nullable as ADR #4347 ](https://github.com/pmd/pmd/issues/4347)
* doc: Use [Java Clean Changes](https://github.com/pmd/pmd/wiki/Java_clean_changes)
  * -> [ [doc] Migration Guide for upgrading PMD 6 --> 7 #4294 ](https://github.com/pmd/pmd/issues/4294)
* doc: Issue triage documentation (howto) -> [ [doc] Update Project Documentation #4292 ](https://github.com/pmd/pmd/issues/4292)
* check for: `@Experimental`, `@Deprecated`, `@DeprecatedUntil700`
  * -> [ [core] Cleanup remaining experimental and deprecated API #4349 ](https://github.com/pmd/pmd/issues/4349)
* maybe move `@InternalApi` into `internal` packages
  * -> [ [core] Consolidate @InternalApi classes #4348 ](https://github.com/pmd/pmd/issues/4348)

## Roadmap

Release candidates are a step towards a complete release. RCs allow e.g. users to test the version.
RCs are real and complete releases, just the version number contains the "RC" suffix.

Release candidates:
* are a finished milestone, but not everything is completed yet
* provide a way to already update and use PMD 7 downstream (e.g. to test integrations)

### Release Candidate 1
**Topic**: Finish Java module

Create this as a tracking issue on its own

### Release Candidate 2
**Topic**: Finish Rules and documentation

### Release Candidate 3
**Topic**: Finish API, delete deprecated stuff, release notes

### Release Candiate 4?
