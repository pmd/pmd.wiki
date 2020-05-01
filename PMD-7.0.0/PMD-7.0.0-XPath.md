Main Issue: ??

# Status

*   unclear

# What's left to do

*   unclear
*   Document `@NoAttribute`

# Related issues

*   Open
    *   [[core] Jaxen adapter implements document nodes incorrectly #1938](https://github.com/pmd/pmd/issues/1938)
    *   [[core] Deprecate XPath 1.0 support #1687](https://github.com/pmd/pmd/issues/1687)
    *   [[core] Generate XSD for attributes and elements exposed through XPath #2217](https://github.com/pmd/pmd/issues/2217)
    *   [[core] XPath and Lists #2451](https://github.com/pmd/pmd/issues/2451)
    *   [[core] XPath expressions return handling #1939](https://github.com/pmd/pmd/issues/1939)
    *   [[core] Jaxen adapter implements document nodes incorrectly #1938](https://github.com/pmd/pmd/issues/1938)
    *   [[core] Match abstract types in XPath queries #1787](https://github.com/pmd/pmd/issues/1787)
    *   [[core] Select XPath version in violationSuppressXPath #1676](https://github.com/pmd/pmd/issues/1676)
    *   [[core] Inconsistent boolean value representation with Jaxen #1244](https://github.com/pmd/pmd/issues/1244)
    *   [[core] Make AST method returning nodes accessible as XPath attributes #1171](https://github.com/pmd/pmd/issues/1171)
    *   [[core] Make boolean XPath attributes accessible with their prefix #1170](https://github.com/pmd/pmd/issues/1170)
    *   [[xml] jaxen xpath function text() does not return an result for a rule #915](https://github.com/pmd/pmd/issues/915)
*   Closed
    *   [[core] Support NoAttribute for XPath #1825](https://github.com/pmd/pmd/pull/1825)

-----

# XPath support improvements

*   XPath 3 support
* Drop Jaxen
  * The issue [#1687 (Deprecate XPath 1.0 support)](https://github.com/pmd/pmd/issues/1687) lists what needs to be done
  * Drop Node#findChildrenWithXPath and replace with [#1622](https://github.com/pmd/pmd/pull/1622)
  * Rules are all migrated to 2.0 in [this branch](https://github.com/oowekyala/pmd/tree/xpath-update-rules)
* Update to Saxon HE -> done in [this branch](https://github.com/oowekyala/pmd/tree/update-saxon-version)
* Rulechain: Transforming XPath expressions to use the rulechain with Saxon (see [#1243 [core] Abstract XPath rulechain conversion using our own XPath parser](https://github.com/pmd/pmd/issues/1243))
    * There's a prototype XPath parser in [this branch](https://github.com/oowekyala/pmd/tree/xpath-parser)
      * Includes a complete JavaCC parser for XPath 3.1
      * Includes a prototype optimiser that, for now, is able to inline the values of properties to allow Saxon's AOT optimizer to prune some branches
      * Rulechain conversion is still TODO
      * Open question: the set of XPath expressions that are valid PMD rules is a subset of all XPath expressions. 
        * The main requirement is that the expression evaluate to a sequence of nodes, and not e.g. of numbers.
        * The set of expressions that can be converted to the rulechain is even stricter
        * So, should we try to enforce that the expression ends up in one of those sets?
* Turn XPathRule into an interface, make each LanguageVersionHandler return an XPathRuleBuilder so that the actual implementation can be language-specific
  * Made possible by the Schema change for XPath rule defs
* Ideally, hide all Saxon-specific stuff from our published API, publish a set of implementation-independent interfaces instead. 
