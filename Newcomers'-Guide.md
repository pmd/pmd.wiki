This is a small guide for GSoC Students and new contributors.

_Note: This is WIP - once this guide has matured, the plan is, to move it to the official documentation._

# 1. Check out PMD

As you want to engage with PMD, your first task is, to find out what PMD is - if you didn't do this already.
Read the [webpage](https://pmd.github.io), install PMD with the [Getting Started Guide](https://pmd.github.io/latest/pmd_userdocs_getting_started.html) and try it out.

We also recommend to read the [[Setup IDE]] documentation and [Building PMD from source](https://pmd.github.io/latest/pmd_devdocs_building.html), which explains how to prepare your local development
environment in order to work on PMD.

Goals: Getting to know PMD, being able to build PMD locally, IDE configured

# 2. Meet the community

Now it's time to say hello to the community. We use mostly GitHub, mailing list and Gitter for communication
and organizing tasks.

Make sure, you use your GitHub account, when signing in into Gitter (and not your Twitter account) - this helps in recognizing you later on.

You can subscribe to our mailing list at: https://lists.sourceforge.net/lists/listinfo/pmd-devel

We have a single chat room: https://gitter.im/pmd/pmd

# 3. Pick an issue

The easiest way to familiarize yourself with the code base is to fix a small bug. You can see all [Good First Issues on GitHub](https://github.com/pmd/pmd/issues?q=is%3Aopen+label%3A%22good+first+issue%22+no%3Aassignee).

When you have chosen an issue that you want to fix, leave a comment, so that we can assign the issue to you. That
way, we can avoid that multiple people are working on the same issue.

Goals: Familiarize with the code base

# 4. Create a fork

When you want to create a pull request later for your fix, then you'll need to work on your own fork. Go to [the pmd repository on GitHub](https://github.com/pmd/pmd) and click the **Fork** button on the top right.

To add the fork locally, execute:

`$ git remote add myfork myfork_url`

where `myfork` is the name of your fork and `myfork_url` the link to your fork repository on GitHub.

_Note:_ It's best practice, to create a separate branch for the fix and not work on the master branch. To create
a new branch, execute:

`$ git checkout -b <branchname>`

Assuming, you are working on issue 123, then you can create a branch called "issue-123".

Now work on the fix and make sure, your changes are actually working. Rebuild pmd and run the tests, e.g.

`$ ./mvnw clean verify -Dpmd.skip=true`

When the build is successful, then commit your changes locally.

# 5. Push your changes

If you think, your changes are ready to be merged, commit them (if you've not done this already) and push
them into your fork:

`$ git push -u myfork <branchname>`

# 6. Create a pull request

Now go to your fork on GitHub and click the button **New pull request**.

**Congratulations!** You have now created your first pull request!

If you know, that your change is not complete yet and you are still working on it, then make sure, you
add the label "is:WIP" (work in progress) to the pull request.

# 7. Wait for the review

Now you need to wait a bit. One of the maintainers or other contributors will have a look at your pull request.
There are two possible outcomes of the review:
* The PR is accepted as is and is finally merged into the master branch.
* The PR is not accepted in the first round and some changes are requested. In that case, you can add additionally commits to your branch and push the branch afterwards. Let the reviewer know, that you have fixed/changed the PR.

While you are waiting for the review, you can also have a look at other PRs and review those. This not only helps the maintainers, it's also another way to learn PMD's code base.

# 8. Further work

**Awesome!** Your pull request has been accepted.
Now you can go on with another issue or with a new feature.



***

**References:**

This guide is heavily inspired by https://api.coala.io/en/latest/Developers/Newcomers_Guide.html

