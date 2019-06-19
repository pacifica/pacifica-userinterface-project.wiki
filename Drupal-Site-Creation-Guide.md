This page describes the process by which Pacifica users can generate a Drupal site with Pacifica services enabled.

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
