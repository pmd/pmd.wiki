This guide explains, how to import the source code of PMD into your favorite IDE and start hacking on PMD.

This guide does not explain, how to use a PMD plugin in your favorite IDE, for this see, please see [Plugins](https://pmd.github.io/#plugins) and [Tools / Integrations](https://pmd.github.io/latest/pmd_userdocs_tools.html).

_Note: this is WIP - once this documentation is matured, it will be moved to the official documentation._

# Table of Contents

1. [Preparation](#preparation)
2. [Eclipse](#eclipse) 
3. [IntelliJ Idea](#intellij-idea)



# Preparation

1.  The first step is, to clone the repository to get the code:

    `$ git clone https://github.com/pmd/pmd.git`

    This creates the subfolder `pmd`, into which the repository is cloned.

    This first step is needed regardless which IDE you are going to use.

    _Note:_ You can also clone the repository from within your IDE, but this is not described here in this guide.

2.  Make sure, you have [Java Platform (JDK) 9](http://www.oracle.com/technetwork/java/javase/downloads/index.html) installed.

3.  To make sure your Maven environment is set-up, run once `./mvnw install`. This will help with Maven IDE integrations. It may take some time, because it will download all dependencies, so go brew some coffee to get ready for the steps to come.

4.  Clone additionally the `build-tools` repository. It contains some settings, we'll later use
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

**TODO**: checkstyle config doesn't seem to work with the latest checkstyle plugin... See [build-tools#5](https://github.com/pmd/build-tools/issues/5).

## Other settings

*   Consider displaying the white space characters: Window, Preferences; General / Editors / Text Editors: Show whitespace characters
*   Insert spaces for tabs also in text files: Window, Preferences; General / Editors / Text Editors: Insert spaces for tabs

## Executing the Designer

Open the class `net.sourceforge.pmd.util.fxdesigner.Designer` via menu "Navigate / Open Type...". Make sure, the class is from the `fxdesigner` package.

The Designer uses JavaFX. But due to a bug in Java9, JavaFX is not available. Therefore, you first need to add
a java8 JRE to eclipse: Menu `Window`, `Preferences`. Then under "Java / Installed JREs" use the "Add..." button to add a java8 JRE.

Right click in the editor window and select "Run as -> Java Application".

## Known Issues

*   pmd-scala project is in error: If you don't want to work on scala, then you can simply close the project.
*   pmd-apex, pmd-ui and other projects are missing the project "pmd-apex-jorje". The project is actually existing,
    but it is not a java project in eclipse.

    Workaround:

    1.   Build the project once from outside eclipse: `$ ./mvnw clean install -f pmd-apex-jorje/pom.xml`
         This installs the dependency in your local maven repository.
    2.   In eclipse, close the project "pmd-apex-jorje". That way, eclipse will use the jar file from the
         local maven repository instead of the project.

# IntelliJ IDEA

1.  Download the community edition of IntelliJ IDEA from [jetbrains](https://www.jetbrains.com/idea/download/).
2.  Install it, that means, extract the archive
3.  Start it with `bin/idea.sh`
4.  In the startup dialog, choose `Import Project` and select the folder, into which PMD's repository has been cloned.
5.  Confirm, that you want to import the project from external Maven model.
6.  You can keep the default settings.
7.  In the dialog `Select Profiles`, make sure, to select the following maven profiles:
    `jdk8-modules`. Otherwise, not all PMD modules will be available.
8.  In a later dialog, select the path to your installed Java JDK. Use at least Java 8.
9.  Finish the wizard and wait a bit, until all PMD modules appear on the left.

## Running Unit Tests

* Open a terminal (Alt + F12 for the integrated terminal) and execute `mvn compile`  
*   Right click on "pmd-core" and select "Maven -> Generate Sources and Update Folders"
*   Right click on "pmd-java" and do the same (generate sources)
*   Right click on "pmd-java" and select "Run 'All Tests'"
* You can run individual unit tests or a single unit test class by right clicking, or CTRL + SHIFT + F10. You can debug the current Run configuration using SHIFT + F9. 

## Setting up Checkstyle

If you don't have the Checkstyle plugin:

* Open `File > Settings` and navigate to "Plugins" on the left
* Click on "Browse repositories" on the bottom
* Search for "Checkstyle-IDEA" and click "Install"
* When done, restart IJ

Once you have the Checkstyle plugin:

* Open `File > Settings` and navigate to "Other settings > Checkstyle" on the left
* Make sure to select the latest Checkstyle version and click Apply
* Add a configuration file with the Add button on the right
* Choose a descriptive name, then tick "Use a Checkstyle file accessible via HTTP" and enter the following URL:
```
https://raw.githubusercontent.com/pmd/build-tools/master/config/src/main/resources/net/sourceforge/pmd/pmd-checkstyle-config.xml
```

## Formatter and inspection configuration

Take some time to tweak your code style settings (formatter) so that it conforms with our Checkstyle config. To do that, go to `File > Settings` then navigate to "Editor > Code Style > Java".

Similarly, configure your inspections so that they conform to the code style, for example flagging switch statements with no `default` case. This takes some time but can make your code much cleaner.
To do that, go to `File > Settings` then navigate to "Inspections > Java".
 

## Running the designer

* We recommend creating and saving a new run configuration (see [IJ doc](https://www.jetbrains.com/help/idea/creating-and-editing-run-debug-configurations.html)), using the "Application" template. On IJ < 2017.3, there is also a "JavaFX Application" template.
* When editing the run configuration, add `-v` to the program arguments, to get debug output
* Be sure to use the classpath of the `pmd-ui` module

## Known Issues

*   Some compilation errors: IntelliJ doesn't seem to automatically run the "generate sources" phase for the sub-modules. You'll need to execute this manually: `mvn generate-sources`
* When editing FXML or CSS files for the designer, IJ sometimes fails to put the updated version in the classpath when running. You need to run `mvn process-resources -pl pmd-ui`. 
* As a quickfix for the two problems above, `mvn compile` is quick to execute when your Ivy dependency cache is up-to-date.
*   If not all modules are appearing, maybe the wrong maven profile has been selected. To fix this, go to menu `View > Maven Projects` and tick the right profiles for your jdk configuration. If you're using JRE 8 (recommended with IJ for PMD), you should tick `jdk8-modules` and `jdk9-disabled`.
* If, when building the whole project, IJ fails on `pmd-scala`, remove the module from `File > Project Structure...` .