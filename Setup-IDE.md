This guide explains, how to import PMD into your favorite IDE and start hacking.

_Note: this is WIP - once this documentation is matured, it will be moved to the official documentation._

# Preparation

The first step is, to clone the repository to get the code:

`$ git clone https://github.com/pmd/pmd`

This creates the subfolder `pmd`, into which the repository is cloned.

This first step is needed regardless which IDE you are going to use.

_Note:_ You can also clone the repository from within your IDE, but this is not described here in this guide.

# Eclipse

1.  Download the latest [Eclipse IDE for Java Developers](http://www.eclipse.org/downloads/eclipse-packages/)
2.  Install it by extract it into a directory of your choice
3.  Start `eclipse`. You'll be asked for a workspace. It's recommended to use a extra, separate new workspace for PMD, because you'll import many projects. Otherwise you might clutter your existing workspace with PMD projects.
4.  Select menu `File`, `Import...`. In the dialog, select `Maven / Existing Maven Projects` and click `Next`.
5.  As `Root Directory` select the directory, into which PMD's repository has been cloned.
6.  Then click `Select All` and then `Finish`.

Now all PMD projects are imported. This might take a while.

## Code Templates

## Checkstyle

## Running unit tests


# IntelliJ

