This page describes the process by which Pacifica users can generate a Drupal site with Pacifica services enabled.

## Composer Dependencies Graph

Below is the `composer` dependencies graph written out in mermaid.
Each box represents a separate Git repository and separate release
cycles all linked together with the chain of `composer.json` files.
This allows Pacifica users to consume different parts of the
dependency chain without consuming the entire thing, unless they
want to.

![Drupal Repository Diagram](https://raw.github.com/pacifica/pacifica-docs/master/drupal/ComposerDepsDiagram.svg)

```mermaid
graph LR
A[Pacifica Project <br/> Template] --> B[Pacifica Core <br/> Install Subprofile]
B --> C
A --> C[Lightning <br/> Install Profile]
A --> D[Other Install <br/> Subprofile]
D --> B
C --> E[Lightning <br/> Drupal]
B --> F[Pacifica Modules]
C --> G[Lightning <br/> Modules]
F --> H[Drupal <br/> Modules]
G --> H
E --> I[Drupal Themes]
D --> J[Drupal Themes]
```

Note: to render the above go to https://mermaidjs.github.io/mermaid-live-editor/ and paste in the text.

## Repository Locations

 1. [Pacifica Project Template](https://github.com/pacifica/pacifica-userinterface-project)
 1. [Pacifica Core Install Subprofile](https://github.com/pacifica/pacifica-userinterface-core)
 1. [Pacifica Modules](https://github.com/pacifica/pacifica-drupal-modules)
 1. [Lightning Install Profile](https://github.com/acquia/lightning)
 1. Lightning Modules
     1. [Lightning API](https://www.drupal.org/project/lightning_api)
     1. [Lightning Media](https://www.drupal.org/project/lightning_media)
     1. [Lightning Core](https://www.drupal.org/project/lightning_core)
     1. [Lightning Layout](https://www.drupal.org/project/lightning_layout)
     1. [Lightning Workflow](https://www.drupal.org/project/lightning_workflow)

## Site Creation Workflow

The steps to create a Pacifica Drupal site are as follows:

 1. Use the composer project template to create your Drupal site. This creates a directory
    `MY_PROJECT` that will contain a `composer.json` file. Additionally, other files as defined
    by the `post-create-project-cmd` in the `scripts` section will also get generated.
    ```
    composer create-project pacifica/userinterface-project MY_PROJECT --no-install
    ```
 1. Change directory to your project and execute `composer install`. The `composer.json` file
    contains `requires` for the composer packages of type `drupal-profile`. The
    `composer-patches` package helps dynamically patching some of the packages during install
    time. The `drupal-scaffold` package helps install Drupal core in the correct way to layout
    the files in the right way.
    ```
    cd MY_PROJECT
    composer install
    ```
 1. (Optional) The layout for your Drupal site is done. This would be a good time to bundle
    your site and transfer the files to the appropriate place to manage your site. Composer
    has a useful command to help with this.
    ```
    composer archive --format=zip
    ```
 1. Installing your site hooks up your Drupal site to the database. There is two ways to do
    this, using `quick-start` and `drush`. The `quick-start` command is available to check
    the install process but is not good for development. Using `drush` is the preferred
    method of installing your site. You will need the database connection
    [URL](https://drushcommands.com/drush-8x/core/site-install/).
    ```
    ./vendor/bin/drush si --db-url=mysql://user:password@localhost:3306/database --site-name=Pacifica pacifica
    ```

## References

 1. [Lightning Install Docs](https://github.com/acquia/lightning/blob/8.x-4.x/README.md)
 1. [Composer Drupal Project](https://github.com/drupal-composer/drupal-project/blob/8.x/README.md)
 1. [Drush Docs](https://drushcommands.com/drush-9x/site/site:install)