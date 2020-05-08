Main Issue: ?? Support for ANTLR based grammars with Swift as an example language

# Status

*   unclear

# Tasks

*   [x] [[core] Node support for Antlr-based languages #1658](https://github.com/pmd/pmd/pull/1658)
*   [x] [[core] [swift] Antlr Base Parser adapter and Swift Implementation #1698](https://github.com/pmd/pmd/pull/1698)
*   [x] [[core] Antlr visitor rules #1774](https://github.com/pmd/pmd/pull/1774)
*   [ ] Clarify API: We should not expose antlr specific API into the PMD's node API
    *   AntlrTokenizer is internal but should be impl, because it is needed to implement a language
        based on antlr - at least AntlrTokenizer.getCharStreamFromSourceCode
    *   How does the impl API look like for Antlr-based languages? -> that leads to the documentation
*   [ ] [[swift] Refactor antlr implementation #2463](https://github.com/pmd/pmd/pull/2463)
*   [ ] [[core] Conflicting contracts of getChild between PMD & Antlr #2235](https://github.com/pmd/pmd/issues/2235)
*   [ ] [[doc] Add ANTLR documentation #1881](https://github.com/pmd/pmd/pull/1881)
*   [ ] Create a sample rule for swift
*   [ ] XPath support for Antlr based grammars
*   [ ] Unit tests for Antlr support
*   [ ] Documentation


-----

See also [[Full Antlr Support|../Taken Ideas Archive#full-antlr-support]]
