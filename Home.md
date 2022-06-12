> ⚠️ **These wiki pages are a work-in-progress, please check back later!**

## About

This repository is an elegant [Minecraft](https://minecraft.net/) mod template for the [Fabric](https://fabricmc.net/) mod loader. It equips mod developers with the various tools and pipelines necessary for smooth development, change management and continuous deployments!

## Features

### Documentation

* A beautiful `README.md` with your mod icon and commonly used [badges](https://shields.io/)
* An automatically generated changelog found under `CHANGELOG.md`
* Contribution guidelines found under `.github/CONTRIBUTING.md` with an accompanied [Code of Conduct](https://www.contributor-covenant.org/) found under `.github/CODE_OF_CONDUCT.md`
* Security Policy found under `.github/SECURITY.md`
* Custom [issue templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository) using intuitive forms and example contacts
* Custom [labels](https://github.com/axieum/fabric-example-mod/labels) to help triage issues, discussions and pull requests
  * `assets`, `build`, `ci`, `documentation` and `i18n`

### Build

* A ready-to-use Gradle build process found under `build.gradle` configurable by the `gradle.properties`
* [Multi-project build](https://docs.gradle.org/current/userguide/multi_project_builds.html) support for nested mods
* Populates `fabric.mod.json` with the mod id, name, and version from `gradle.properties`
* Adds the project's `LICENCE.txt` to all distributions

### CI/CD

* Uses [GitHub Actions](https://github.com/features/actions) to trigger builds and deployments
  * Build, test and lint projects on any pull request to ensure the integrity of your codebase
  * Applies labels to pull requests that make changes to certain files

#### Deployment

* Publish to [CurseForge](https://www.curseforge.com/minecraft)
  * With additional distributions, e.g. sources jar
  * With project dependencies
* Publish to [Modrinth](https://modrinth.com/)
  * With additional distributions, e.g. sources jar
  * With project dependencies
* Publish to [GitHub Packages](https://pkg.github.com/)
* Triggers [googleapis/release-please](https://github.com/googleapis/release-please) on changes to [release branches](https://github.com/axieum/fabric-example-mod/blob/main/.github/CONTRIBUTING.md#continuous-integration--deployment-cicd) to automate the deployment process
  * Determines the next version (`[major].[minor].[patch]`) based on [commit messages](https://github.com/googleapis/release-please#how-should-i-write-my-commits) and updates `gradle.properties`
  * Generates/updates the `CHANGELOG.md`
  * Runs `gradle publish` which in turn uploads to [CurseForge](https://www.curseforge.com/minecraft), [Modrinth](https://modrinth.com/), and [GitHub Packages](https://pkg.github.com/)
  * Publishes to [GitHub Releases](https://docs.github.com/en/github/administering-a-repository/releasing-projects-on-github/about-releases)

#### Code Quality

* Uses [Checkstyle](https://checkstyle.org/) for code linting with an extensive configuration found under `.checkstyle.xml`
  * Uses [K&R indentation style (Kernighan & Ritchie Style)](https://en.wikipedia.org/wiki/Indentation_style#K&R_style) which can easily be switched to the [1TBS variant](https://en.wikipedia.org/wiki/Indentation_style#Variant:_1TBS_(OTBS))
  * Adds the following [import groups](https://checkstyle.sourceforge.io/config_imports.html#ImportOrder): `com.mojang`, `net.minecraft`, `net.fabricmc` and `your.package.here`
* Provides a [.editorconfig](https://editorconfig.org/)
* Adds [JetBrains Annotations](https://www.jetbrains.com/help/idea/annotating-source-code.html) (compile only) to better describe null constraints, etc.
* Sets up [JUnit](https://junit.org/) for tests