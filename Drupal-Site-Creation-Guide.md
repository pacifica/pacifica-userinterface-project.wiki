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
A[Pacifica Project <br/> Generator] --> B[Pacifica Core <br/> Install Subprofile]
B --> C
A --> C[Lightning <br/> Install Profile]
A --> D[Other Install <br/> Subprofile]
D --> B
C --> E[Lightning <br/> Drupal]
B --> F[Pacifica Modules]
C --> G[Lightning <br/> Modules]
F --> H[Drupal <br/> Modules]
G --> H
```
