This document provides brief descriptions of candidate projects that are still in their inception stage. As such, the exact scope, expected output and required knowledge to tackle such projects may still be unknown.

Once mature, these ideas are promoted to [this document](https://github.com/pmd/pmd/wiki/Project-Ideas-%5BMature%5D)


# Data Flow Analysis

Raik Schroeder, a graduate student at [Fachhochschule Stralsund](http://www.fh-stralsund.de/) has written a DFA layer that should enable
us to write some more complicated rules - stuff like common subexpression elimination, loop invariant code motion
(and code hoisting suggestions), shrink wrapping, and partial redundancy elimination. The code is currently in CVS
in the net.sourceforge.pmd.dfa packages, and we're going through it now figuring out what rules we can write
that use it.  We should be able to use it to simplify some current rules, as well.

The Data Flow Analysis framework needs a revamp. There are a number of existing issues and areas of improvement yet to be explored.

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


# Low hanging fruits

TODO
maybe we find some (old) bugs…

**Expected outcome:**

**Skills required/preferred:**