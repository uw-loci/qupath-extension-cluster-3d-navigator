# Cluster 3D Navigator developer glossary

One name per concept in new code, comments and docs. The project-wide rules are in
`agents/extension-team/shared/NAMING_AND_CONCEPTS.md` (QPSC monorepo). This extension is a thin
GPL-3.0 shell over the Apache-2.0 library `cluster3d-core`: the terms, the preference keys and
the pane's API are in that library's glossary,
`cluster3d-core/documentation/developer/GLOSSARY.md`. Everything below was read from the code.

## Terms

| Concept | Use | Where |
|---|---|---|
| Shell | this extension: a menu item and one window that hosts the library's pane | `Cluster3DNavigatorExtension`, `ui/Cluster3DNavigatorWindow` |
| Core pane | `Cluster3DNavigatorPane` from `cluster3d-core`; all behavior lives there | `cluster3d-core` |

## Never change

- **The split itself**: code that reads cells, draws or navigates belongs in `cluster3d-core`,
  so QP-CAT's "3D View" tab gets it too. This repository holds only what is specific to the
  standalone window.
- **The dependency form**: `cluster3d-core` is not transitive and is shaded into this jar;
  build order is `cluster3d-core` `publishToMavenLocal` first.
- **Menu item** `Open 3D navigator...` under the extension's menu, named in the user
  documentation.
- **Preference keys**: none of its own; every setting uses the library's `cluster3dnav.` keys.

There is no scripting API class and nothing is written to an image or a project.
