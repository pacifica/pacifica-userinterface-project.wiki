This page describes the process by which Pacifica users can generate a Drupal site with Pacifica services enabled.

## Composer Dependencies Graph

Below is the `composer` dependencies graph written out in mermaid.
Each box represents a separate Git repository and separate release
cycles all linked together with the chain of `composer.json` files.
This allows Pacifica users to consume different parts of the
dependency chain without consuming the entire thing, unless they
want to.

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

 A. [Pacifica Project Template](https://github.com/pacifica/pacifica-userinterface-project)
 B. [Pacifica Core Install Subprofile](https://github.com/pacifica/pacifica-userinterface-core)
 C. [Pacifica Modules](https://github.com/pacifica/pacifica-drupal-modules)
 D. [Lightning Install Profile](https://github.com/acquia/lightning)
 E. Lightning Modules
   1. [Lightning API](https://www.drupal.org/project/lightning_api)
   1. [Lightning Media](https://www.drupal.org/project/lightning_media)
   1. [Lightning Core](https://www.drupal.org/project/lightning_core)
   1. [Lightning Layout](https://www.drupal.org/project/lightning_layout)
   1. [Lightning Workflow](https://www.drupal.org/project/lightning_workflow)
