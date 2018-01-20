This guide explains, how to import PMD into your favorite IDE and start hacking.

_Note: this is WIP - once this documentation is matured, it will be moved to the official documentation._

# Preparation

1.  The first step is, to clone the repository to get the code:

    `$ git clone https://github.com/pmd/pmd.git`

    This creates the subfolder `pmd`, into which the repository is cloned.

    This first step is needed regardless which IDE you are going to use.

    _Note:_ You can also clone the repository from within your IDE, but this is not described here in this guide.

2.  Make sure, you have [Java Platform (JDK) 9](http://www.oracle.com/technetwork/java/javase/downloads/index.html) installed.

3.  Clone additionally the `build-tools` repository. It contains some settings, we'll later use
    for configuring IDE:

    `$ git clone https://github.com/pmd/build-tools.git`

# Eclipse

1.  Download the latest [Eclipse IDE for Java Developers](http://www.eclipse.org/downloads/eclipse-packages/)
2.  Install it by extract it into a directory of your choice
3.  Start `eclipse`. You'll be asked for a workspace. It's recommended to use a extra, separate new workspace for PMD, because you'll import many projects. Otherwise you might clutter your existing workspace with PMD projects.
4.  Close the welcome screen, if it is shown.
5.  Select menu `File`, `Import...`. In the dialog, select `Maven / Existing Maven Projects` and click `Next`.
6.  As `Root Directory` select the directory, into which PMD's repository has been cloned.
7.  Then click `Select All` and then `Finish`.

You might be asked about a missing m2e connectors for the scala plugin. You can simply select `Resolve All Later` and ignore this problem for now.

Now all PMD projects are imported. This might take a while. All the projects will appear on the left inside the `Package Explorer`.

## Running unit tests

To verify, that the basics work, right-click on the `pmd-java` project and select `Run As -> JUnit Test`. If everything is well, the project will be built and the unit tests are executed.


## Code Templates, Formatter

1.  Menu `Window` -> `Preferences`
2.  Under `Java / Code Style / Code Templates`:
    Click `Import...` and choose the file `config/eclipse/pmd-eclipse-codetemplates.xml` from the "build-tools" repository.
3.  Under `Java / Code Style / Formatter`:
    Click `Import...` and choose the file `config/eclipse/pmd-eclipse-code-formatter.xml` from the "build-tools" repository.
4.  Under `Java / Code Style / Clean Up`:
    Click `Import...` and choose the file `config/eclipse/pmd-eclipse-code-cleanup.xml` from the "build-tools" repository.
5.  Click `Apply and Close`

## Checkstyle

We are going to install two plugins: The checkstyle plugin itself and the m2e-code-quality plugin, which seamlessly activates and configures checkstyle in eclipse according to the maven configuration of PMD.

1.  Menu `Help`, `Install New Software...`
2.  Enter the URL `http://eclipse-cs.sourceforge.net/update/` into the text field and press enter.
3.  Select the checkbox for "Checkstyle" and click `Next`
4.  Restart eclipse if you are requested to do so.
5.  Install the next plugin for the URL `http://m2e-code-quality.github.com/m2e-code-quality/site/latest`
6.  This time, select only "Checkstyle configuration plugin for M2Eclipse" and click `Next`
7.  Restart eclipse if you are requested to do so.
8.  Finally right click on one project in the package explorer. Select `Maven / Update project...` in the context 
    menu. In the dialog, select all projects and click `OK`.

**TODO**: checkstyle config doesn't seem to work with the latest checkstyle plugin...

## Other settings

*   Consider displaying the white space characters: Window, Preferences; General / Editors / Text Editors: Show whitespace characters
*   Insert spaces for tabs also in text files: Window, Preferences; General / Editors / Text Editors: Insert spaces for tabs

## Known Issues

*   pmd-scala project is in error: If you don't want to work on scala, then you can simply close the project.
*   pmd-apex, pmd-ui and other projects are missing the project "pmd-apex-jorje". The project is actually existing,
    but it is not a java project in eclipse.

    Workaround:

    1.   Build the project once from outside eclipse: `$ ./mvnw clean install -f pmd-apex-jorje/pom.xml`
         This installs the dependency in your local maven repository.
    2.   In eclipse, close the project "pmd-apex-jorje". That way, eclipse will use the jar file from the
         local maven repository instead of the project.

# IntelliJ

