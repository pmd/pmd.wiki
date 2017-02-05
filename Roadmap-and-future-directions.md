This is taken from [future.md](https://github.com/pmd/pmd/blob/d484469fdf43f72fa4b629e8605a4cc0fb0fdf20/src/site/markdown/overview/future.md), enriched with the [mailing list discussions](https://sourceforge.net/p/pmd/mailman/message/35474532/) and moved to the wiki here, so that it hopefully becomes a living document...

***

Want to know what's coming? Or, better, wanna contribute ? Here is the page listing what are our plans -
when we have ones, for the future of PMD. It also give you hints at part of the code we would like to clean -
that you may want to clean to contribute to the project!

Of course, an easy way to contribute is too check out the [github bug tracker](https://github.com/pmd/pmd/issues) or [sourceforge bug tracker](https://sourceforge.net/p/pmd/bugs/) and see if you can fix some issues -
some could be quite easy, we simply have not the time to look at them all!

At last, if you want to contribute, register on the [pmd-devel](https://sourceforge.net/p/pmd/mailman/pmd-devel/) mailing list, and come discuss with us!
See also [CONTRIBUTING.md](https://github.com/pmd/pmd/blob/master/CONTRIBUTING.md).

## Roadmap

This roadmap contains all the different bigger ideas, that PMD's developers have in mind right now.
Some topics are in the works already, some can be picked. See also [Project Ideas [Inception]](Project-Ideas-%5BInception%5D) and [Project Ideas [Mature]](https://github.com/pmd/pmd/wiki/Project-Ideas-%5BMature%5D).

The topics listed here will eventually moved to the Project Ideas pages.

*Please note that, of course, there is no warranty about when those 'features' will be finished, if they ever are.*


Mature descriptions available:

*   [Full Antlr support](https://github.com/pmd/pmd/wiki/Project-Ideas-%5BMature%5D#full-antlr-support)
*   [Complete type resolution for Java](https://github.com/pmd/pmd/wiki/Project-Ideas-%5BMature%5D#complete-type-resolution-for-java)
*   [Metrics framework](https://github.com/pmd/pmd/wiki/Project-Ideas-%5BMature%5D#metrics-framework)
*   [Auto fixable issues](https://github.com/pmd/pmd/wiki/Project-Ideas-%5BMature%5D#auto-fixable-issues)
*   [Easy installation packages](https://github.com/pmd/pmd/wiki/Project-Ideas-%5BMature%5D#easy-installation-packages)

Inception phase:

*   Predicatable release cycle: [See below](#predictable-release-cycle)
*   Single Jar release: [See below](#single-jar-release)
*   Better symbol analysis: [See below](#better-symbol-analysis)
*   Miscellaneous changes: [See below](#miscellaneous-changes)
*   Rule Ideas: [See below](#rule-ideas)
*   Further thoughs: [See below](#further-thoughts)
*   Code Cleanups: [See below](#code-cleanups)
*   Better documentation: [See below](#better-documentation)
*   Performance / Incremental analysis: [See below](#performance--incremental-analysis)
*   Further modularization: [See below](#further-modularization)
*   Complete XML based language modules: [See below](#complete-xml-based-language-modules)
*   UI Tools: [See below](#ui-tools)
*   Eclipse Plugin: [See below](#eclipse-plugin)
*   More Languages: [See below](#more-languages)
*   [Data Flow Analysis and Control Flow Graph](https://github.com/pmd/pmd/wiki/Project-Ideas-%5BInception%5D#data-flow-analysis-and-control-flow-graph)
*   [Add Support for TypeScript](https://github.com/pmd/pmd/wiki/Project-Ideas-%5BInception%5D#add-support-for-typescript)
*   [Dead Code Detection](https://github.com/pmd/pmd/wiki/Project-Ideas-%5BInception%5D#dead-code-detection)
*   [Clean Code Ruleset](https://github.com/pmd/pmd/wiki/Project-Ideas-%5BInception%5D#clean-code-ruleset)
*   [Multiple languages mixed](https://github.com/pmd/pmd/wiki/Project-Ideas-%5BInception%5D#multiple-languages-mixed)



## Predictable release cycle

I think it would be easier for users if they knew when new versions are
coming out. Checkstyle releases ~once a month, Gradle releases ~once a
month.

Being able to just roll-out whatever we got so far keeps delivering value
to users.

Of course, this is only doable if releases are automated. Ideally, we would
be able to do them from Travis.

   - Setting private (secure) config params with all needed credentials to
   publish artifacts.
   - Changing the script to run a check on whether to publish after the
   build or not. For instance, by checking if the current commit corresponds
   to a release tag.

All we would need to do to trigger a release if properly configured would
be to push a tag on the release commit for each version to be released. And
let Travis build, package and upload.

Also, this would allow any developer able to push a tag to perform a
release, even without direct access to Maven Central.

Uploading to SF will probably require some handwritten curl operations, but
is probably doable.

The releases are currently semi-automated. The process is described
under "PMD Release Process" [1] and I've put that into an interactive
shell script [2].
This has some simple checks integrated, e.g. executing the built binary.
If we provide a defined set of files for such an integration test, we
can automate this, too. Most of the time I spend waiting for uploading
the artifacts. Since sourceforge had a major outage last year, I started
to upload the files additionally to github - which I do manually via
browser. But this can be automated, too, I guess.
I expect more challenges to execute the maven release on travis... The
tag is created during release preparation (mvn release:prepare). So,
this would be executed by a developer/committer. Travis would then need
to figure out, that mvn release:prepare had been called and execute mvn
release:perform. Usually, the release plugin stores some parameters in a
properties file, which is created during mvn release:prepare and this
won't be available for travis. But - we might be able to simply execute
"mvn deploy" with the appropriate release profiles from the tag.
That brings us as far as to a staged repository which contains the
released artifacts. Currently I manually login to Nexus at Sonatype [3],
close the staging repo and promote it, so that it will be synced to
central. If I remember correctly, there are some solutions, to automate
this last step, too.
So, probably possible...

[1]: http://pmd.github.io/pmd-5.5.2/customizing/pmd-release-process.html
[2]: https://github.com/pmd/pmd/blob/master/do-release.sh
[3]: https://oss.sonatype.org/


   - Having Travis figure out mvn release:prepare has been called

Travis set ups the environment variable $TRAVIS_TAG with the name of the
tag if currently building a tag commit. A simple if [[ ! -z "$TRAVIS_TAG"
]]; then mvn release:perform; fi will do the charm.

   - Usually, the release plugin stores some parameters in a properties
   file, which is created during mvn release:prepare and this won’t be
   available for travis.

I confess I have no idea what this property file contains, but I’m sure it
can be generated manually and passed to mvn release:perform through
arguments. If I had some more details I’d gladly put something together.

   - Currently I manually login to Nexus at Sonatype [3], close the staging
   repo and promote it, so that it will be synced to central. If I remember
   correctly, there are some solutions, to automate this last step, too.

Yes there are
<http://central.sonatype.org/pages/apache-maven.html#deploying-to-ossrh-with-apache-maven-introduction>;,
I’ve done it before. Still, GPG signatures must happen in Travis for this,
but we can set that up as secure config keys.

   - Uploading to Sourceforge

As I see on the page you shared, it’s already automated with an rsync,
again, with private / secure config keys for SF credentials should be
enough.

   - Uploading to Github

Github offes a great API for releases
<https://developer.github.com/v3/repos/releases/>;. We can generate a token
<https://github.com/settings/tokens>; with proper permmissions, store it as
a secure / private Travis setting, and just use curl around (or write a
small ruby script using octokit <https://github.com/octokit/octokit.rb>; )

If you can get me more info on the property files generated by mvn
release:prepare I’ll gladly put something together for that.


## Single Jar release

First would it be possible to release a single jar file? The recent change
to distribute PMD in 30+ separate jar files is a pain for me to repackage
and distribute with the plugin. I've written an ant file that that unjars
them, adjusts the CPD services files, and rejars them all into a single jar
file. At the moment, I'm not including the scala since without them, the
combined jar file is about 5.5 MB, the scala files would add about another
20 MB and it's not a real popular language for jEdit users.

That would be definitely possible. This would be a "uber"-jar and could
be generated by the pmd-dist module along with the current pmd-bin-*.zip
file.
The question however is this: Which language modules should be included?
If we include all languages, then it will become huge, as you pointed out.
We could create several flavors: pmd-all, pmd-all-without-scala,
pmd-"most common", ...

Another possible packaging could be those languages that have both PMD and
CPD support, that is, leave out those that only have CPD support.



## Better symbol analysis

Currently PMD only looks at one source file at a time.  Instead, it should resolve symbols across classes.
This will eliminate some open bugs and enable a lot more rules to be written. However, it'll taken some doing,
because it'll require parsing of class files. Lots of work here.


## Miscellaneous changes

**These are things which really should be done, but just haven't been gotten to yet:**

*   Enhance Rule Designer to allow testing of the violation suppress Regex and XPath.
*   Reconcile the util.designer and util.viewer packages.  Two versions of the
    same thing.  Designer is more up to date, but Viewer has a nice MVC design.
*   Need a JUnit test to check for "dead" Rules, that is those not used by any RuleSet.
*   Rule JUnit tests should verify the Test class follows expected naming
    conventions just like the Rules need to.

## Rule Ideas

*   Do we have a rule to style check for multiple declarations and chained
    assignments? (e.g. int a, b;  int a = b = x;)

*   java-design: PositionalIteratorRule. This rule seems to be not fully implemented yet. It would detect multiple calls to `Iterator.next()` within a loop. See [PositionalIteratorRule.java](https://github.com/pmd/pmd/blob/master/pmd-java/src/main/java/net/sourceforge/pmd/lang/java/rule/design/PositionalIteratorRule.java) and [testdata](https://github.com/pmd/pmd/blob/master/pmd-java/src/test/resources/net/sourceforge/pmd/lang/java/rule/design/xml/PositionalIteratorRule.xml).

*   java-design: TooManyHttpFilter. Ensure that not more than x Servlet filters are in the code. Only [testdata](https://github.com/pmd/pmd/blob/master/pmd-java/src/test/resources/net/sourceforge/pmd/lang/java/rule/design/xml/TooManyHttpFilter.xml) is available.

*   java-basic: AvoidUsingHardCodedURL. Similar to AvoidUsingHardCodedIP.

*   testng rules: [#1447 Provide TestNG rules similar to the existing JUnit rules](https://sourceforge.net/p/pmd/bugs/1447/)

*   Fully implemented Rule, but not in any ruleset: [UnnecessaryCastRule](https://github.com/pmd/pmd/blob/master/pmd-java/src/main/java/net/sourceforge/pmd/lang/java/rule/migrating/UnnecessaryCastRule.java). Will need test cases!

## Further thoughts

**These are food for thought, perhaps future items.  If you think you'd like to
work on one of these, check with pmd-devel to see what the current thoughts
on the topic.**

*   CPD needs work on use of Language.  It currently is hardcoded to only
    handled Java 1.4.  Integrate CPD needs into core PMD where appropriate.
    Otherwise, drive CPD behavior based off of core PMD, instead of duplicating
    some logic.

*   Need a more flexible and powerful scheme for classifying files to various
    Languages.  At a minimum, should have the ability to specify which
    file extensions you want to be used for a language (e.g. not everyone uses
    .jsp for JSP extensions, some use .jspx, .xhtml, etc.).  Also, consider
    hooks into the LanguageVersionDiscoverer process for classifying a
    File/String to a LanguageVersion of a specific Language, one could imaging
    using a 'magic' system like Unix uses to tell different versions of files
    apart based on actual content.

*   Should we change Node interface to something like 'Node&lt;T extends Node&lt;T>>',
    and then declare the language specific node interfaces to be something like
    'JavaNode extends Node&lt;JavaNode>'?  This could allow anything on the Node
    interface to return the language specific node type instead of generic
    node.  For example, ASTStatement.jjtGetParent() to return a JavaNode,
    instead of a Node.  This is a rather huge change, as the Node interface is
    one of the pervasive things in the PMD code base.  Is the extra work of using
    the Node interface with properly with generics, worth the omission of
    occasional some casting?

*   Should multiple Languages be able to claim a single source file?  Imagine
    XML format JSP file, for which you've defined a ruleset which uses JSP and
    XML rules.  Stating that certain XML rules also can map to the JSP language
    extensions could be useful.  This means Source file to LanguageVersion
    mapping is not 1-1, but 1-many, we'd need to deal with this accordingly.

*   Additional changes to Rule organization within RuleSets as discussed on
    [this forum thread](https://sourceforge.net/p/pmd/discussion/188194/thread/b840897c/).
    
*   Figure out a way to allow Rules to deal with parentheses and blocks, which
    introduce certain repetitive (and generally ignorable for most Rules)
    structures into the AST tree.  Some rules are making special effort
    (e.g. ConfusingTernaryRule) to detect these AST patterns.  Perhaps a
    "normalized" AST structure can be created which will make the AST appear
    consistent regardless of how many parens are presented, or how many blocks
    have been created (e.g. default block inserted, duplicates collapsed).
    This should be configurable on per Rule basis similar to TR and SymbolTable.

## Code cleanups

Some of the code is a bit sloppy:

*   RuleSetFactory is a mess.  It needs to be refactored into something that has layers, or decorators, or something.
*   Cleanups would be welcome for ConstructorCallsOverridableMethod and DoubleCheckedLocking
*   The Designer GUI is a bit messed up; the bottom panes look funny.
*   The grammar has some odd bits:
    *   BlockStatement has an odd hack for class definitions inside methods
    *   enumLookahead() seems like a bit of overkill, can it use Modifiers somehow?
    *   The whole "discardable node" thing seems wasteful
    *   Does ExtendsList need that 'extendsMoreThanOne' thing?
    *   ClassOrInterfaceBodyDeclaration has a monstrous lookahead to check for enums
    *   ClassOrInterfaceType gloms together dotted names... is that the right thing to do?
    *   Some complicated annotations are currently broken


## Better documentation

I guess, this will be really helpful to attract new users and developers. The tasks are to design a modern landing page and create content for both end-users and developers. See also the issues
[#1523](https://sourceforge.net/p/pmd/bugs/1523/),
[#1524](https://sourceforge.net/p/pmd/bugs/1524/),
[#1525](https://sourceforge.net/p/pmd/bugs/1525/).

There are a couple of open questions, such as:

*   Where should the documentation live?
*   In a separate repository or near the code? It gives us more freedom in
changing/creating the documentation, but it's a bit a coordination issue
when releasing a new version or adding a new rule (which might or might
not be available in the latest release).
*   Still using maven site?
*   Should we support a downloadable offline documentation?

I believe we need a more streamlined experience for new users to help them
setup the tool on their chosen IDE / build tool, and setup a working
RuleSet. Currently the process involves reading a bit about how the RuleSet
xml formats is, then going through the huge list of rules available and
their options, and choose which ones to add. I believe we can help a lot on
this with 2 simple things:

   1. Have a Quickstart page which covers all steps (tool integration,
   ruleset configuration) in explicit order. There is no such thing on the
   current web.
   2. Provide one or more default RuleSets to be used out of the box
   (similar to what Checkstyle does). We can be conservative on which rulesets
   to have enabled, and let advanced users expand and improve them.

Also of note, we are not even mentioning Gradle as an integration for PMD
on either the current site nor the new proposal, but PMD is a first class
citizen for Gradle
<https://docs.gradle.org/current/userguide/pmd_plugin.html>;.

I personally see no value in being able to download any extra
documentation. I for one never felt the need for it.

To get users started, the jEdit plugin lets the user choose to use a set of
default rules. The selected rules are those suggested by PMD best practices
-- unused code, basic rules, some design rules, a few controversial rules,
and imports rules. This seems to be a pretty good starting place.

Are you referring to
http://pmd.github.io/pmd-5.5.2/overview/bestpractices.html or do we have
a more details "official" recommendation?
Would be also interesting to compare, which tools have which rules by
default enabled... (maven, gradle, ...)

What about https://readthedocs.org/ ?


## Performance / Incremental Analysis

It would be great to have some performance tests, that
would automatically signal, if the PMD runs slower. Another related
topic is incremental analysis, see
[#1538](https://sourceforge.net/p/pmd/bugs/1538/). Credit for this idea
goes to @jsotuyod.

Performance is a feature. Fast & accurate reports mean high value for low
cost. There is great unlocked potential to improve PMD’s performance. In
particular, at least for Java, there are 2 great areas of improvement:

   1. Parser: The lookahead on several rules of the grammar ends up looking
   for too much before committing to parsing it (I found and fixed a couple of
   these already). Unfortunately, finding these and improving the grammar is
   hard. Requires enabling DEBUG_LOOKAHEAD for JavaCC and reading the
   crappy output it prints to decipher what’s going on.

   2. Type Resolution: Even though on 5.5.2 is significantly faster, it’s
   still the slowest step when analyzing large projects and I believe there is
   still room for improvement. This one so far has proved to be easier, just
   requiring a profiler and some patience.

These however, will probably have a lower perceived impact than the
incremental build proposal, since that one would be part of the core,
affect all languages, and would avoid lots of parsing / type resolution on
it’s own, so I’d definitely start with incremental analysis before resuming
incremental improvements.

As for performance testing, I love the idea. Doing it however is
non-trivial since accurate meditions require:

   - to account for the JVM warmup when measuring both baseline and current
   versions
   - to count on reliable hardware where CPU / disk availability are not an
   issue

I’ve done it for a Gradle plugin I wrote for static code analysis
<https://github.com/monits/static-code-analysis-plugin>; and suffered a lot
with Travis:

   1. I had to make the Travis.org config much more complex to be able to
   run all tests with all individual executions under 50’
   2. I have lots of false positives, were rerunning an individual build
   once or twice ends up passing.
   3. It takes so much time to run on Travis that it’s usually impractical
   to wait for it to finish on PRs.

It would be great if we were using a real CI such as a hosted Jenkins,
where we could run the performance tests on a nightly build with known and
dedicated hardware, but that’s wishful thinking…



## Further modularization

Each language is right now in an own maven
module. However, for releasing, all the modules are released at the same
time, although only a few have changes. The idea is, to have an own
repository per language. There will be some challenges for releasing
(e.g. which versions are compatible and work together). It would foster a more plugin-like
structure for the languages.
Credit for this idea goes to Joseph Allen.

Right now it’s pretty common to manually override the used version of PMD
when using Maven / Gradle to be able to use the latest one immediately, we
even do it ourselves
<https://github.com/pmd/pmd/blob/master/pom.xml#L465-L475>;. Having
mismatched versions would not only require the need for a compatibility
table, but would also make it harder to know if we are using the latest
version of each module.

Even if the moved pmd-core from a top-level dependency to a transitive one
(meaning, people would just say “I want pmd-swift 5.6.0”, not all the
pieces), it would still cause confusion when using different pmd “flavors”
throughout the same project. Think for instance having pmd-java 5.8.3,
pmd-jsp 5.6.0 and pmd-javascript 5.6.2 for a single Java webapp project.

Assuming that pmd-core is super-stable, would be able to take pmd-core
and then the latest versions of the language modules, you need - and
they would work flawlessly together. PMD could release 3 or 4 times in
the year a bundle - the binary distribution, which contains all modules.
But throughout the year, we could release the single language modules as
needed...

## Complete XML based language modules

The idea is, that PMD understands
some kind of XML (or some other format), that describes all aspects of a
language module: the grammar, the AST nodes, the available rules. PMD
would execute/interpret this module (or plugin). With this in place, it
might be easier to add/modify a language. Credit for this idea goes to
Joseph Allen.

I guess PMD would either generate code out of
this "language description in XML format" at runtime/compile time or
interpret this "language description" at runtime.

## UI Tools

PMD contains currently a couple of UI tools (GUI for CPD,
Designer, and some more). It would be nice to do a complete rewrite to
provide "official" GUIs as frontends.

See also https://github.com/NutterzUK/pmd and [Discussion](https://sourceforge.net/p/pmd/discussion/188194/thread/3048a4d3/) and [Mailing List](https://sourceforge.net/p/pmd/mailman/pmd-devel/thread/556AD478.5090101%40users.sourceforge.net/#msg34159375)

We could maybe also reenable the webstart link ... from time to time,
there are users complaining that the link doesn't work on the homepage...

For UI tools, I do care about them. It is quite simple to integrate the
rule designer as is into jEdit. For my point of view, it's okay to separate
them as you need to, but back to my first comment, it would be nice to put
everything into a single jar file.

jEdit currently requires Java 7, however, many of our users are running
Java 8 and it is only a matter of time, and not much time, I suspect, that
the minimum for jEdit will be Java 8. jEdit doesn't use any javafx, but
it's been included in the java runtime since java 7, so I don't think that
would be a problem.


## Eclipse Plugin

The question is: Keep it alive or just drop it? There
is an alternative already: https://acanda.github.io/eclipse-pmd/

Question: Does this alternative plugin support multiple languages, that is other languages than Java?


## More Languages

We currently support many languages, but most
languages can be used only for CPD. It would be great to have for the
existing languages modules full PMD support, too.


