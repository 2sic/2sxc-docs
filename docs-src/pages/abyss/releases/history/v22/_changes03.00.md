
### 2sxc v22.03.00 (2026-12-02)

#### Highlights

1. Check all Apps for path issues with Linux and re-release
1. Major rework of the Tutorial App - removing all `dynamic` examples to clearly only promote typed code.

#### Bugfixes

1. 🐞 DNN ☢️ previous release accidentally activated NewtonSoft on custom APIs, reverted back to System.Text.Json.
1. 🪲 App Management - Content-Type dialog wasn't showing all details
1. 🪲 Edit with reduced permissions (DNN) had trouble looking up entities for the picker from the backend
1. 🪲 Edit with reduced permissions (DNN) had trouble looking up Unique-Checks from the backend
1. 🪲 Copying an entity into a field list needed patching because the JS Toolbar removed some context information, resulting in a copy which was not added to the list.

#### Internal and Code Hygiene

1. Further improvements on context injection
1. Improve SoC on AppsCache
1. Rework AppsCache to use Keyed Dependency Injection (deprecated old concept of Service Switcher)
1. Refactor ToolbarBuilder SoC
1. Refactor how the `CmsBlock` DataSource finds out about the current context (previously it was quite hacky).
