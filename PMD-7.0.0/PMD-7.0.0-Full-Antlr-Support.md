Main Issue: ?? Support for ANTLR based grammars with Swift as an example language

# Status

*   2020-05-11: basic support for antlr is done, but API clarification is needed. This will
    lead to additional refactoring and documentation update. Blocked by [[PMD 7.0.0 API|PMD-7.0.0-API]].

# Tasks

**This is the proposed content of #issue-to-be-created**

*   [x] [[core] Node support for Antlr-based languages #1658](https://github.com/pmd/pmd/pull/1658)
*   [x] [[core] [swift] Antlr Base Parser adapter and Swift Implementation #1698](https://github.com/pmd/pmd/pull/1698)
*   [x] [[core] Antlr visitor rules #1774](https://github.com/pmd/pmd/pull/1774)
*   [x] Create a sample rule for swift. That's already done:
    *   Java based rules
        *   category/swift/bestpractics.xml/ProhibitedInterfaceBuilder
        *   category/swift/bestpractics.xml/UnavailableFunction
    *   XPath rules
        *   category/swift/errorprone.xml/ForceCast
        *   category/swift/errorprone.xml/ForceTry
*   [x] XPath support for Antlr based grammars. Since we have rules, XPath is assumed to be working.
*   [ ] Clarify API for Antlr based languages
    *   We should not expose antlr specific API into the PMD's node API (this is addressed by #2463)
    *   AntlrTokenizer is internal but should be impl, because it is needed to implement a language
        based on antlr - at least AntlrTokenizer.getCharStreamFromSourceCode
    *   How does the impl API look like for Antlr-based languages? -> that leads to the documentation
    *   AntlrBaseRule uses already a different concept than JavaccBasedRules
        (where is the visitor or is the rule a visitor?). This indicates missing work on API design
        in general.
    *   This task probably depends on [[PMD 7.0.0 API|PMD-7.0.0-API]]
    *   This task creates another refactoring task (implementing the proposed API).
*   [ ] [[swift] Refactor antlr implementation #2463](https://github.com/pmd/pmd/pull/2463)
    *   This solves [[core] Conflicting contracts of getChild between PMD & Antlr #2235](https://github.com/pmd/pmd/issues/2235)
*   [ ] [[doc] Add ANTLR documentation #1881](https://github.com/pmd/pmd/pull/1881)
    *   There exists some doc, but that needs to be overhauled for changes in API.
    *   Key users of the doc: language implementers, that want to add a new language to PMD based
        on a antlr grammar.
    *   Other users of the doc: rule writers, that want to write a new rule for a language
        implemented using antlr (here comes the difference between AnltrBaseRule and AbstractRule...)
    *   This task depends on the API Clarification

-----

See also [[Full Antlr Support|../Taken Ideas Archive#full-antlr-support]]
