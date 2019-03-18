# XPath support improvements

* Drop Jaxen
  * boolean comparison @Private=’true’... -> drop compatibility? autofix? -> autofix is not hard
  * Drop Node#findChildrenWithXPath and replace with [#1622](https://github.com/pmd/pmd/pull/1622)
* Update to Saxon HE -> done in [this branch](https://github.com/oowekyala/pmd/tree/update-saxon-version)
* Rulechain: Transforming XPath expressions to use the rulechain with Saxon
    * [#1243 [core] Abstract XPath rulechain conversion using our own XPath parser](https://github.com/pmd/pmd/issues/1243)
    * [#1244 [core] Inconsistent boolean value representation with Jaxen](https://github.com/pmd/pmd/issues/1244)
* Turn XPathRule into an interface, make each LanguageVersionHandler return an XPathRuleBuilder so that the actual implementation can be language-specific
  * Made possible by the Schema change for XPath rule defs
* Ideally, hide all Saxon-specific stuff from our published API, publish a set of implementation-independent interfaces instead. 
