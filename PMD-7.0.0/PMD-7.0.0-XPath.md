Main Issue:

# Status

# What's left to do

# Related issues

-----

# XPath support improvements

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
