Main Issue: ??

# Status

*   2020-05-14: First proposal of tasks done. 1 done, 11 open, 3 optional

# Tasks

**This is the proposed content of #???**

-   [x] [[core] Support NoAttribute for XPath #1825](https://github.com/pmd/pmd/pull/1825)
-   [ ] \[doc] Document XPath API `@NoAttribute`
-   [ ] [[core] Jaxen adapter implements document nodes incorrectly #1938](https://github.com/pmd/pmd/issues/1938)
    
    We probably don't need to fix this, since Jaxen will be removed. Won't fix for PMD 6.
    
    But it's worth to document in that in the XPath rule guide: what is the document node, what the root node
    and how to search (in other words: what's the difference between `/RootNode`, `//RootNode`,
    `/child::RootNode`, `/self::RootNode`, ...).
    
    `/` -> virtual document node, `(/)[self::document-node()]` is a sequence with the document-node in it,
    `(/)[self::document-node(element(CompilationUnit))]` is a sequence with the document-node in it, if the
    document has "CompilationUnit" as a root node.
    
    I'd suggest to rephrase this task.
    
-   [ ] [[core] Select XPath version in violationSuppressXPath #1676](https://github.com/pmd/pmd/issues/1676)
    
    :warning: This is something to be done on the master/PMD 6 branch first, to enable compatibility.
    
    There will be a intermediate rule set schema, that supports both old way of declaring suppressions via
    violationSuppressXPath / violationSuppressRegex and the new way with explicit elements (suppressions/xpath und suppressions/regex).
    For PMD 7, we'll should additionally provide a cleaned schema (not sure yet, whether that's neccessary).
    
    *Note:* This also depends on [[PMD 7.0.0 API|PMD-7.0.0-API]] - ruleset schema
    
-   [ ] [[core] Deprecate XPath 1.0 support #1687](https://github.com/pmd/pmd/issues/1687)
    
    * That task is actually about **removing** XPath 1.0 support, that means, remove Jaxen.
    * Deprecated `Node#findChildrenWithXPath` and replace with [[core] NodeStream API #1622](https://github.com/pmd/pmd/pull/1622) in PMD 7.
    * Rules are all migrated to 2.0 in [this branch](https://github.com/oowekyala/pmd/tree/xpath-update-rules).
      This has been merged with PMD 6.23.0.
    
-   [ ] [[core] XPath and Lists #2451](https://github.com/pmd/pmd/issues/2451)
    
    :warning: Needs to be done on master/PMD 6 branch.
    
    That's about deprecating Lists as XPath attributes. Possible via `@DeprecatedAttribute`.
    Lists support will be gone when updating saxon.
    
-   [ ] \[core] Update Saxon library for XPath
    
    * XPath 3 support
    * Update to Saxon HE -> done in [this branch](https://github.com/oowekyala/pmd/tree/update-saxon-version)
    
-   [ ] [[core] XPath expressions return handling #1939](https://github.com/pmd/pmd/issues/1939)
    
    That's a bug. We can consider to fix it on master/PMD 6 as well.
    
-   [ ] [[core] Make boolean XPath attributes accessible with their prefix #1170](https://github.com/pmd/pmd/issues/1170)
    
    The new behaviour needs to be described in the doc for language implements (it's part of the AST API).
    
    :warning: For ease of migration, we should probably do this on master and expose the attributes in both ways
    and deprecate the old way.

-   [ ] [[xml] jaxen xpath function text() does not return an result for a rule #915](https://github.com/pmd/pmd/issues/915)
    
    Needs to be verified, that it works with Saxon/XPath 2.0. Won't fix for Jaxen, since we're removing it.
    
-   [ ] [[core] Inconsistent boolean value representation with Jaxen #1244](https://github.com/pmd/pmd/issues/1244)
    
    :x: Won't fix, because we remove Jaxen. The problem is described on
    https://pmd.github.io/latest/pmd_userdocs_extending_writing_xpath_rules.html#migrating-from-10-to-20
    
    So, I'd say, nothing left to do here.

-   [ ] [[core] Abstract XPath rulechain conversion using our own XPath parser #1243](https://github.com/pmd/pmd/issues/1243)
    
    Rulechain: Transforming XPath expressions to use the rulechain with Saxon
    
    There's a prototype XPath parser in [this branch](https://github.com/oowekyala/pmd/tree/xpath-parser)
    *   Includes a complete JavaCC parser for XPath 3.1
    *   Includes a prototype optimiser that, for now, is able to inline the values of properties to allow Saxon's AOT
        optimizer to prune some branches
    *   Rulechain conversion is still TODO
    *   Open question: the set of XPath expressions that are valid PMD rules is a subset of all XPath expressions. 
        *   The main requirement is that the expression evaluate to a sequence of nodes, and not e.g. of numbers.
        *   The set of expressions that can be converted to the rulechain is even stricter
        *   So, should we try to enforce that the expression ends up in one of those sets?

    :x: I'd say, we don't need it, since we have now rulechain support for XPath. But it has some interesting
    ideas, like support for XPath 3.1 as a PMD language...

*   Optional improvements ("nice to have")
    -   [ ] [[core] Generate XSD for attributes and elements exposed through XPath #2217](https://github.com/pmd/pmd/issues/2217)
    -   [ ] [[core] Match abstract types in XPath queries #1787](https://github.com/pmd/pmd/issues/1787)
    -   [ ] [[core] Make AST method returning nodes accessible as XPath attributes #1171](https://github.com/pmd/pmd/issues/1171)
