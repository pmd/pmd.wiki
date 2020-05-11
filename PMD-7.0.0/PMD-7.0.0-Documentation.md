Main Issue: [[doc] Documentations improvements tracker #1139](https://github.com/pmd/pmd/issues/1139)

# Status

*   unclear

# What's left to do

*   unclear

# Related issues

*   Open
    *   [[core] questions for getting all ruleset #1335](https://github.com/pmd/pmd/issues/1335)
    *   [[doc] Combine two different documentation on Building from source into one #985](https://github.com/pmd/pmd/issues/985)
    *   [[RFC] [doc] Provide step-by-step guides to enhance PMD #906](https://github.com/pmd/pmd/issues/906)
    *   [[doc] Improve documentation for Suppression #893](https://github.com/pmd/pmd/issues/893)
    *   [[doc] Documentation requests #597](https://github.com/pmd/pmd/issues/597)
    *   [[doc] Produce rule documentation with properties #1712](https://github.com/pmd/pmd/issues/1712)
    *   [[doc] Further (java)doc improvements #2433](https://github.com/pmd/pmd/issues/2433)
*   Closed
    *   [[doc] Generate docs for PMD 7 #1769](https://github.com/pmd/pmd/pull/1769)
    *   [[core] Host own javadoc on docs.pmd-code.org #2417](https://github.com/pmd/pmd/pull/2417)


-----

# First details

## **Key Feature List** of PMD in general

*   Custom rules
*   XPath
*   share rulesets (cli, maven, ...)
*   AST - expressive, higher-level than spotbugs
*   multiple languages


## Documentation
*   https://github.com/pmd/pmd-examples/tree/apex-only-dist
*   Remove references to the sourceforge forum ("... If you think this can be improved..."). Foster
    the "Edit me on github" link.
*   Document how to test SNAPSHOT versions of PMD
    *   use the correct maven repository... which one?
*   More step by step guides ("walkthrough")
    *   TOOD: which ones are missing?
*   Add gradle docu
    *   We have ant and maven examples, but gradle is missing
*   Migration Guide: Upgrade PMD 6 -> 7
*   Improved rule overview (selecting by labels, grouping, etc.), search by keyword, etc.
    *   Currently rules are only grouped by category. Additional groupings would be great.
*   Rule documentation with properties examples [#1712 Produce rule documentation with properties](https://github.com/pmd/pmd/issues/1712)
*   Documentation about the designer & stuff
*   XPath: Functions and Versions
*   Floating TOC on the right
    *   E.g. this: https://afeld.github.io/bootstrap-toc/
*   Better documentation of internals
    *   Usage of [plantuml](http://en.plantuml.com/), e.g. via https://github.com/yegor256/jekyll-plantuml
* See also https://github.com/pmd/pmd/wiki/Roadmap-and-future-directions#better-documentation
*   More concrete examples/use cases, e.g. `-min` cli parameter.
*   Compatibility Notes PMD 6 -> PMD 7:
    *   For the statistical rules (like NcssCount, ExcessivePackageBodyLineCount, ...) the parameter "minimum"
        is now an integer and not a decimal anymore. See [#2005](https://github.com/pmd/pmd/pull/2005),
        [#1772](https://github.com/pmd/pmd/pull/1772), [#1750](https://github.com/pmd/pmd/pull/1750).
*   Generate a rule catalog in json during build. During build is required, as the rule properties are only
    available at runtime. So in additional of the rule doc that is generated, also generate a json doc.
    With that json, we can write a simple javascript app, where one can click-together a custom ruleset.
    That could be sort of a light-weight rule set editor.
*   PMD Doc: in the header should always be the latest stable version and the release date of this version. Then
    it's simple to see, when the last release was.
*   PMD Doc: Useful would be a overview of supported java versions vs. PMD version. Maybe in combination with Maven plugin.
    That should help to answer the questions like: minimum required version of PMD for supporting Java xyz.
*   PMD Doc: FAQ section, based on questions from github / stackoverflow

