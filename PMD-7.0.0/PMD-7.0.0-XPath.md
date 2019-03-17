# XPath support improvements

* Drop Jaxen
  * boolean comparison @Private=’true’... -> drop compatibility? autofix? -> autofix is not hard
  * Drop Node#findChildrenWithXPath and replace with a Stream-based, type safe API. Probably much more efficient. See also [Saxon HE doc](http://www.saxonica.com/documentation/index.html#!xpath-api/s9api-xpath):
> From Saxon 9.9, additional methods exploiting the Java 8 Streams API become available to navigate directly from XdmNode instances. In many cases these will be faster and more convenient than navigation using XPath. For example, instead of executing the XPath expression .//chapter[@title='Introduction'] to find a specific element within a document, it is possible to use the Java expression node.select(descendant("chapter").where(eq(attribute("title"),"Introduction)")).asNode().
    
  * That API is a nice, but it's not typesafe. We could do it better, see my [prototype](https://github.com/oowekyala/pmd/blob/e4502b1a87d4562dba4f8b2be966fbd1dd44efad/pmd-core/src/main/java/net/sourceforge/pmd/lang/ast/stream/NodeStream.java), and an [example usage](https://github.com/oowekyala/pmd/blob/node-stream-api/pmd-java/src/main/java/net/sourceforge/pmd/lang/java/rule/bestpractices/ForLoopCanBeForeachRule.java#L251-L267). It's verbose but overall quite nice.
* Update to Saxon HE 
* Rulechain: Transforming XPath expressions to use the rulechain with Saxon
    * [#1243 [core] Abstract XPath rulechain conversion using our own XPath parser](https://github.com/pmd/pmd/issues/1243)
    * [#1244 [core] Inconsistent boolean value representation with Jaxen](https://github.com/pmd/pmd/issues/1244)
* Turn XPathRule into an interface, make each LanguageVersionHandler return an XPathRuleBuilder so that the actual implementation can be language-specific
  * Made possible by the Schema change for XPath rule defs
* Ideally, hide all Saxon-specific stuff from our published API, publish a set of implementation-independent interfaces instead. 
