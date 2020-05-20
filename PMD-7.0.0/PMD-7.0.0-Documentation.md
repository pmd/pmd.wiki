Main Issue: [[doc] Documentations improvements tracker #1139](https://github.com/pmd/pmd/issues/1139)

# Status

*   2020-05-14: first proposal of tasks to be done. 4 done, 31 open.

# Tasks

**This is the proposed content of #1139**

*   [x] General
    -   [x] [[doc] Generate docs for PMD 7 #1769](https://github.com/pmd/pmd/pull/1769)
    -   [x] [[core] Host own javadoc on docs.pmd-code.org #2417](https://github.com/pmd/pmd/pull/2417)
*   [ ] Layout / Styling
    -   [ ] \[doc] Add floating table-of-contents (toc) on the right
        
        This is especially useful for pages that are bigger than one screen. We have some space
        on the right of the screen, where we can display a sticky toc box.
        
        Note: for the mobile usage of the page, we probably have no space to have this toc always
        visible. So for the start, we don't provide this here.
         
        Possible library to use: https://afeld.github.io/bootstrap-toc/
        
    -   [ ] \[doc] Integrate plantuml into doc generation
    
        This enables to use simple UML diagrams in the documentation where it makes sense. I suggest
        to use [plantuml](http://en.plantuml.com/). It's available [under various licenses](https://plantuml.com/de/faq#6gn09guo09ncka3pkmxn).
        
        Integration could be done like here: https://github.com/yegor256/jekyll-plantuml
        
    -   [ ] \[doc] Improve "Edit me on github" button
        
        Foster the "Edit me on github" link:
        
        * Add the button additional at the bottom with some more explaining text, e.g. "This
          documentation is writting in markdown. If there is something missing or can be improved,
          edit this page on github and create a PR: \[button\]".
        * Add a smaller button in the section heading line of each section
        * Remove references to the sourceforge forum ("... If you think this can be improved...").
        
    -   [ ] \[doc] Improve sticky header bar
        
        Display the latest stable version and the release date of that version.
        Then it's simple to see, when the last release was and how old the documentation
        is.
        
*   [ ] Content
    -   [ ] \[doc] Improve Landing Page pmd.github.io
        * Prominently describe the **key features** of PMD:
            * Custom rules
            * XPath
            * share rulesets (cli, maven, ...)
            * AST - expressive, higher-level than spotbugs
            * multiple languages
        * Improve visibility of the Documentation button on the home page
        * Remove older releases from the home page
            
            Create an archive section, maybe we can just provide a directory listing.
            The download should only offer the latest version.
            
        * Fix Mobile Usability issues: Text too small to read, Content wider than screen,
            Viewport not set, Clickable elements too close together (issues found by
            google search console). See https://support.google.com/webmasters/answer/9063469#error-types
            
    *   User Documentation
        -   [x] [[docs] Update docs about writing rules #2267](https://github.com/pmd/pmd/pull/2267) (done in 6.22.0, XPath: Functions and Versions)
        -   [x] [[doc] Provide documentation for gradle integration and
            plain java API integration #2283](https://github.com/pmd/pmd/pull/2283) (done in 6.22.0, Add gradle docu)
        -   [ ] [[doc] Improve documentation for Suppression #893](https://github.com/pmd/pmd/issues/893)
        
            * Some formulations in the first section are confusing
            * State clearly which languages support `// NOPMD` suppressions
            * Provide a better index for suppression alternatives by language?
              I guess people say "how do I suppress this in Java" rather than
              "let's see if I can suppress this with an annotation…"
            * At least cross-link with [CPD Suppressions](https://pmd.github.io/latest/pmd_userdocs_cpd.html#suppression)
              section, as people may look for it here.
              
        -   [ ] [[doc] Document rule chain #597](https://github.com/pmd/pmd/issues/597)
            
            * What's the difference between normal rule execution?
            * What's the benefit? --> performance
            
        -   [ ] \[doc] Improve our index for newcomers
        
            what's Static Code Analysis, benefits, concept of soundness, etc.
            
            That's about a general introduction that should answer questions like: what can PMD do
            for me, why should I use it, what are alternatives, what does PMD not do (e.g. guarantee
            bug free software, ...)
            
            Compare PMD to other tools such as Checktyle and FindBugs / SpotBugs focusing on: 
            Analysis speed, analysis power, scope of rules, maybe a rule equivalency chart where
            applicable?
            
        -   [ ] \[doc] Create a Getting started series to replace the getting-started panel
            
            * More concrete examples/use cases, e.g. `-min` cli parameter - "How to use PMD"
            * "I want to use PMD. I use maven. How?" (or ant or maven)
              Create specific PMD Example Projects - https://github.com/pmd/pmd-examples
              Similar what JUnit does: https://junit.org/junit5/docs/current/user-guide/#overview-getting-started-example-projects
            * "I want to use different rulesets for the main code and for the test code"
            * "I have some generated source that I don't want to check"
            * "I want to have a nice html report and a xml report for further tooling"
            * "I want to have my build failing for severe violations only, but still want
              to have all violations in the generated report"
            * Show cases, sample reports: That could be: "look, that's the result when
              you run PMD with the quickstart ruleset against this open source project..."
              We had this once...: https://pmd.sourceforge.io/scoreboard.html
        
        -   [ ] \[doc] Update the footer to add links to the "getting help" page
        -   [ ] \[doc] Create/rework FAQ page
            
            FAQ section, based on questions from [github](https://github.com/pmd/pmd/issues?q=label%3Aa%3Aquestion)
            and [stackoverflow](https://stackoverflow.com/questions/tagged/pmd)
            
            Currently the FAQ is here: https://pmd.github.io/latest/pmd_projectdocs_faq.html
            
            But: the FAQ page in project docs is irrelevant or lacks content.
            
            Remove userdocs/Best Practices and move into FAQ.
            
        -   [ ] \[doc] Rework rule guidelines
            
            Current content: https://pmd.github.io/latest/pmd_userdocs_extending_rule_guidelines.html
            
            Rewrite or dispatch the Rule guidelines. Details about PMD's formatting settings and
            build process are irrelevant and belong to the devdocs section. This section's intended
            audience is developers than want to write rules for themselves. Pushing their rules back
            to PMD should be suggested, but the relevant doc should be linked and not duplicated
            here (it's also out of date).
            
            Mention quality aspects like having tests (both positive and negative cases). That will
            help when refactoring/changing anything and is a prove that the rule works as intended.
            
            What should be in the message of a rule? What should be in the description? E.g.
            Description should start with a summary as a first sentence (like javadoc). And then
            provide further explanations (why is this best practice, what would/could happen if...,
            possible consequences / impacts / conflicts with other rules, ...).
            While we might not provide this information for each built-in rule out of the box,
            it would be good to have a guideline to refer to as in "that's what we would like to have".
            
            Remove Jaxen reference here.
            
        -   [ ] \[doc] Review guides for writing java/xpath rules for correctness with PMD 7
            
            * current page: https://pmd.github.io/latest/pmd_userdocs_extending_writing_rules_intro.html
              and the others in this section
            * variable interpolation in violation messages
            * PMD's special XPath functions
              (matches, typeIs, typeIsExactly, getCommentOn, metric (that is actually documented))
            
        -   [ ] \[doc] Review documentation for features and usage of the designer for correctness with PMD 7
            
            * That's basically [The rule designer](https://pmd.github.io/latest/pmd_userdocs_extending_designer_reference.html).
            
        -   [ ] \[doc] Merge CI integrations into Other tools / integrations.
            
            It does not make sense to have a page for three sentences.
            
            Also verify the content of the "Tools / Integration".
            
        -   [ ] \[doc] Language specific documentation for java
            
            Provide an overview of supported java versions vs. PMD version.
            Maybe in combination with Maven plugin. That should help to answer the questions like:
            What is the minimum required version of PMD for supporting Java 14.
            
    *   Developer Documentation
        -   [ ] [[core] Promote wiki pages to standard doc pages #2492](https://github.com/pmd/pmd/issues/2492)
            
            * Keep CONTRIBUTING.md and improve it:
                * see https://help.github.com/en/github/building-a-strong-community/setting-guidelines-for-repository-contributors)
                * explain about the regression tester: when you create a PR, this is what happens:
                  ci will build it, regression tester comments on it, the maintainer will have a look
                  and provide feedback like requesting changes
                * define/refine guidelines for PR submission
                * keep CONTRIBUTING.md concise, more details can be added to
                  [Developer Resources](https://pmd.github.io/latest/pmd_devdocs_development.html).
            * Move [Setup IDE](https://github.com/pmd/pmd/wiki/Setup-IDE) from wiki into the
              documentation and link from Contributing.
            * Move [Newcomers' Guide](https://github.com/pmd/pmd/wiki/Newcomers%27-Guide into
              the documentation)
            * Remove BUILDING.md - it overlaps with
              [Building PMD from source](https://pmd.github.io/latest/pmd_devdocs_building.html).
              However, CONTRIBUTING should link to it.
            * Describe how to build and test (= verify) a single module without
              rebuild whole PMD repository
            * Document how to test SNAPSHOT version of PMD. Snapshots versions of PMD
              are also published in a public maven repository, that can be used in custom
              projects -> how to do this... 
            
        -   [ ] [[doc] Further (java)doc improvements #2433](https://github.com/pmd/pmd/issues/2433)
        -   [ ] \[doc] Update the Writing Documentation page itself
            
            To add info about e.g. necessary tags. It should also be enforced for pages to
            feature a summary, otherwise they don't display well on tag indices and such
            
        -   [ ] \[doc] Using the benchmarking feature of PMD
            
            * There is one reference to this feature in rule guidelines.
            
        -   [ ] \[doc] Provide a high-level overview of PMD's building blocks
            
            *   that's a basic overview of internals with uml diagrams (based on plantuml)
            *   PMD high-level building blocks (impl, such as: threading, phases, concepts)
            *   Depends partly on [[PMD 7.0.0 API|PMD-7.0.0-API]] because of the naming of the concepts
                and API
            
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


