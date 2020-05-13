Main Issue: [[doc] Documentations improvements tracker #1139](https://github.com/pmd/pmd/issues/1139)

# Status

*   unclear

# What's left to do

*   Layout / Styling
    *   Floating TOC on the right
        *   E.g. this: https://afeld.github.io/bootstrap-toc/
    *   Usage of [plantuml](http://en.plantuml.com/), e.g. via https://github.com/yegor256/jekyll-plantuml
    *   Foster the "Edit me on github" link. Remove references to the sourceforge forum ("... If you
        think this can be improved...").
    *   PMD Doc: in the header should always be the latest stable version and the release date of
        this version. Then it's simple to see, when the last release was.
*   Content
    *   Landing Page
        *   Prominently describe the key features of PMD - see below
    *   User Documentation
        *   Documentation about the designer & stuff
        *   We have some content for creating rules already
        *   Improve doc for creating test cases with the designer
        *   FAQ section, based on questions from github / stackoverflow
        *   Useful would be a overview of supported java versions vs. PMD version. Maybe in combination with Maven
            plugin. That should help to answer the questions like: minimum required version of PMD for
            supporting Java xyz.
        *   More concrete examples/use cases, e.g. `-min` cli parameter - "How to use PMD"
        *   Show cases, sample reports
    *   Developer Documentation
        *   Contributors Guidelines (see https://help.github.com/en/github/building-a-strong-community/setting-guidelines-for-repository-contributors)
        *   Setting up IDE - currently in wiki
        *   Building and Testing (also single modules)
        *   Better documentation of internals with uml diagrams (based on plantuml)
            *   PMD high-level building blocks (impl, such as: threading)
            *   Depends partly on [[PMD 7.0.0 API|PMD-7.0.0-API]]
        *   Document how to test SNAPSHOT versions of PMD
            *   use the correct maven repository... which one?
        *   PMD Examples - https://github.com/pmd/pmd-examples
            *   https://github.com/pmd/pmd-examples/tree/apex-only-dist
        *   More step by step guides ("walkthrough")
            *   TOOD: which ones are missing?
            *   [ ] [[RFC] [doc] Provide step-by-step guides to enhance PMD #906](https://github.com/pmd/pmd/issues/906)
    *   Project Documentation
        *   Document issue management (how to deal with duplicates...)
        *   Update: how to merge pull requests
        *   Remove roadmap and future direction page from docs -> wiki
    *   Migration Guide: Upgrade PMD 6 -> 7
        *   Compatibility Notes PMD 6 -> PMD 7:
            *   For the statistical rules (like NcssCount, ExcessivePackageBodyLineCount, ...)
                the parameter "minimum" is now an integer and not a decimal anymore. See [#2005](https://github.com/pmd/pmd/pull/2005),
                [#1772](https://github.com/pmd/pmd/pull/1772), [#1750](https://github.com/pmd/pmd/pull/1750).
    *   Rule Reference
        *   Improved rule overview (selecting by labels, grouping, etc.), search by keyword, etc.
            *   Currently rules are only grouped by category. Additional groupings would be great.
            *   Depends on [[PMD 7.0.0 API|PMD-7.0.0-API]] / Ruleset Schema changes
        *   Generate a rule catalog in json during build. During build is required, as the rule
            properties are only available at runtime. So in additional of the rule doc that is
            generated, also generate a json doc. With that json, we can write a simple javascript app,
            where one can click-together a custom ruleset. That could be sort of a light-weight rule
            set editor.
        *   Provide one or more default RuleSets to be used out of the box
            (similar to what Checkstyle does). We can be conservative on which rulesets
            to have enabled, and let advanced users expand and improve them.
            This is kind of a "official" recommendation / vetted rulesets.


# Related issues

*   [x] [[doc] Generate docs for PMD 7 #1769](https://github.com/pmd/pmd/pull/1769)
*   [x] [[core] Host own javadoc on docs.pmd-code.org #2417](https://github.com/pmd/pmd/pull/2417)
*   [x] XPath: Functions and Versions: [[docs] Update docs about writing rules #2267](https://github.com/pmd/pmd/pull/2267) (done in 6.22.0)
*   [x] Add gradle docu [[doc] Provide documentation for gradle integration and plain java API integration #2283](https://github.com/pmd/pmd/pull/2283) (done in 6.22.0)
*   [ ] [[core] questions for getting all ruleset #1335](https://github.com/pmd/pmd/issues/1335)
*   [ ] [[doc] Combine two different documentation on Building from source into one #985](https://github.com/pmd/pmd/issues/985)
*   [ ] [[doc] Improve documentation for Suppression #893](https://github.com/pmd/pmd/issues/893)
*   [ ] [[doc] Documentation requests #597](https://github.com/pmd/pmd/issues/597)
*   [ ] [[doc] Produce rule documentation with properties #1712](https://github.com/pmd/pmd/issues/1712)
*   [ ] [[doc] Further (java)doc improvements #2433](https://github.com/pmd/pmd/issues/2433)

-----

# First details

## **Key Feature List** of PMD in general

*   Custom rules
*   XPath
*   share rulesets (cli, maven, ...)
*   AST - expressive, higher-level than spotbugs
*   multiple languages

