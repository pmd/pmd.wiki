Main Issue: [[doc] Documentations improvements tracker #1139](https://github.com/pmd/pmd/issues/1139)

# Status

*   2020-05-14: first proposal of tasks to be done. 4 done, 31 open.

# Tasks

**This is the proposed content of #1139**

*   [ ] Content
    *   Developer Documentation
        -   [ ] [[RFC] [doc] Provide step-by-step guides to enhance PMD #906](https://github.com/pmd/pmd/issues/906)
            The goal is to help getting started with customizing / enhancing PMD.
            
            *   PMD Examples - https://github.com/pmd/pmd-examples
            *   https://github.com/pmd/pmd-examples/tree/apex-only-dist
            *   More step by step guides ("walkthrough")
            *   TOOD: which ones are missing?
    -   [ ] \[doc] Update Project Documentation
        *   Document issue management (how to deal with duplicates, with old issues,...)
        *   Update: how to merge pull requests (merge vs. rebase, commit message for merges,
            milestoning issues/PRs, ...)
        *   Document how to update the ruleset (and other) schema
            * What needs to be considered for compatibility?
            * Where does the schema need to be published? And how?
            * What namespace identifiers to use
        *   Remove roadmap and future direction page from docs -> wiki
    -   [ ] \[doc] Short project history
        
        Might be interesting in general. Where did PMD start, how was the journey, etc.
        
        Could reuse some content of the book by Tom Copeland and https://www.datarespons.com/code-quality-assurance-with-pmd/
    -   [ ] \[doc] Migration Guide for upgrading PMD 6 --> 7
        *   Differ between use cases, e.g.
            * I'm using only built-in rules -> check whether the ruleset/rules are still available,
              have the same properties, etc.
            * I'm using custom rules -> make sure to have good test coverage for your custom rules first.
              if XPath, need to migrate to XPath 2.0. if Java, some APIs/ASTs might have changed.
            * I've extended PMD with a custom language...
            * I've extended PMD with a custom feature...
        *   General approach: Update to the latest PMD 6.x version and try to fix deprecation warnings
        *   Compatibility Notes PMD 6 -> PMD 7:
            *   For the statistical rules (like NcssCount, ExcessivePackageBodyLineCount, ...)
                the parameter "minimum" is now an integer and not a decimal anymore.
                See [[core] Remove statistical rule (final step) #2005](https://github.com/pmd/pmd/pull/2005),
                [[java] Remove java statistical rules #1772](https://github.com/pmd/pmd/pull/1772),
                [[apex] Remove apex statistical rules #1750](https://github.com/pmd/pmd/pull/1750).
        *   Differences between XPath 1.0 and 2.0 (focused on practicality, eg how to transition)
            
            This is already in place: [Writing XPath rules - Migrating from 1.0 to 2.0](https://pmd.github.io/latest/pmd_userdocs_extending_writing_xpath_rules.html#migrating-from-10-to-20)
        *   See also [[Java_clean_changes]]
    *   Rule Reference
        -   [ ] \[doc] Generate a complete rule catalog in a machine-readable format
        
            This should be initially a simple csv format (with columns for rule name, ruleset, language,
            description, since, deprecation, unique rule reference, properties, etc.)
            for ease to use in spreadsheet software.
            
            Additionally a more structured format using JSON should be provided, which makes it easier
            to use in the browser.
            
            The rule catalog needs to be generated during the  build (e.g. in pmd-doc), as the rule
            properties are only available at runtime.
            
            This allows to use this later for: comparing the rules between two releases (which rules
            are new, which are deprecated now, etc.), consuming the catalog in a ruleset builder
            or editor.
            
            *Note:* This depends on [[PMD 7.0.0 API|PMD-7.0.0-API]] - the ruleset schema
            
            This solves: [[core] questions for getting all ruleset #1335](https://github.com/pmd/pmd/issues/1335) - this issue can be reused for that task.
            
        -   [ ] \[doc] Create a simple online Ruleset Editor
            
            This is basically a Javascript app that uses the generatedd rule catalog in JSON
            format and presents a simple UI:
            * A list of available rules
            * Filters to narrow down the list of rules (language, name, category, tags, ...)
            * A list of selected rules
            * A button to export the selected rules as a ruleset XML file
            
            In a second phase, when a rule in the "selected rules" is selected, one can configure
            the properties and priority.
            
            In a third phase, we could provide support for file-filters (includes, excludes, ...)
            
            In a fourth phase, we could support importing an existing ruleset so that one can
            continue modifying the ruleset with that editor.
            
            I guess, for PMD 7.0, the first phase would already be value to get experience
            how useful this is. Note, that this editor doesn't replace the rule reference
            documentation, since the editor won't display all information (like example configurations,
            examples, full description, ...).
            
        -   [ ] [[doc] Produce rule documentation with properties #1712](https://github.com/pmd/pmd/issues/1712)
            *Note:* This depends on [[PMD 7.0.0 API|PMD-7.0.0-API]] - the ruleset schema
            
            With a `<example-config>` element in the rule definition schema, we can render such
            concrete examples / use cases.
            
        -   [ ] \[doc] Improve rule index
        
            Currently rules are only grouped by language and category. With the introduction of
            labels / tags, we can generate additional rule lists.
            
            We have currently a section [Additional Rulesets](https://pmd.github.io/latest/pmd_rules_java.html#additional-rulesets)
            for each language which lacks overview - you would need to click into each rule
            to read the description.
            
            Make sure, the labels etc. can be searched by the search box in the header.
            
            The grouping by labels/tags can be used to present use-case-based rulesets?
            
        -   [ ] \[doc] Provide use-case based default rulesets
            
            Provide one or more default RuleSets to be used out of the box
            (similar to what Checkstyle does). We can be conservative on which rulesets
            to have enabled, and let advanced users expand and improve them.
            This is kind of a "official" recommendation / vetted rulesets.


