Main Issue: [[all] Integrate new PMD logo #1931](https://github.com/pmd/pmd/issues/1931)

# Status

*   2020-05-11: New logo has been selected via a call for logo + vote (#1663). The result is this:
    
    ![New PMD Logo](https://user-images.githubusercontent.com/1573684/58763687-836eaf80-855e-11e9-8506-9b6130a92628.png)
    
    Now it needs to be implemented at the various places.

*   2020-05-14: 9 open tasks.

# Tasks

---

**This is the proposed content of #1931**

With #1663 we decided for a new logo, now we need to integrate it into the various locations for PMD 7.

- [ ] Update PMD 7 Logo on landing page

  Changes need to happen on the branch [pmd7](https://github.com/pmd/pmd.github.io/tree/pmd7)
  in https://github.com/pmd/pmd.github.io.

  Enable automatic deployment to https://pmd-code.org/pmd7/ for preview via travis (jekyll build, scp, ...).
  Exclude "pmd-*" directories, the docs will be hosted on docs.pmd-code.org. This makes the landing page
  manageable.

  Adjust the coloring of the landing page. Also favicon.

- [ ] PMD 7 Logo page

  Create a page, where the official PMD logo can be downloaded. Decide and describe the license (probably CC BY).

  This is the go-to-page in our documentation from where to get the logo in order to integrate it into other products

  The Logo needs to be provided ready to use in different formats / sizes as a logo and icon.

- [ ] Update PMD 7 Logo in documentation

  The preview location is https://docs.pmd-code.org/pmd-doc-7.0.0-SNAPSHOT/.

  Changes need to happen on the branch [pmd/7.0.x](https://github.com/pmd/pmd/tree/pmd/7.0.x)
  in the main repo https://github.com/pmd/pmd.

  See path `docs/images/logo`.

  Also adjust the coloring of the documentation: color theme should use green instead of blue (heading, primary
  button color, ...).

  Also add the logo to README.md.

- [ ] Update PMD 7 Logo in the Designer

  Use the branch [compat-7.0](https://github.com/pmd/pmd-designer/tree/compat-7.0).

  Integrate the new logo ("branding").

- [ ] Update PMD 7 Logo in eclipse pmd plugin

  Create a branch for pmd 7 (https://github.com/pmd/pmd-eclipse-plugin)

  Integrate the new logo ("branding").


When releasing:

- [ ] Merging the various branches (landing page, doc, designer, eclipse)

After release:

- [ ] Update PMD 7 Logo on https://github.com/organizations/pmd/settings/profile
- [ ] Update PMD 7 Logo on https://sourceforge.net/p/pmd
- [ ] Update PMD 7 Logo for https://github.com/pmd-bot



# Related issues

*   Depends on
    *   [x] [Call For Logo #1663](https://github.com/pmd/pmd/issues/1663)
    *   [x] [[core] Host own javadoc on docs.pmd-code.org #2417](https://github.com/pmd/pmd/pull/2417)

