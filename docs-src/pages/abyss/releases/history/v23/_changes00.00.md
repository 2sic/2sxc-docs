
### 2sxc v23.00.00 (2026-12-21)

#### Highlights

1. 🆔 Unique value on fields can be enforced, and are auto-enforced on `url` fields.
1. Data tables now show two columns for used/uses to better indicate relationships and improve sorting by this criteria.
1. ✈️ Copilot model generator can now auto-generate models when content-types or fields change.
1. Preparing for LTS - probably in January.

#### Razor and Code Enhancements 🪒

1. 🪒 New `MyModel.Get<T>()` method without key name, for objects which have a single instance of the specified type.
1. 🪒 New `MyModel.GetService<T>()` method to get or create a service, possibly reusing a previously passed in service.
1. 🧑🏼‍💻 New Interface `ICustomModel` to mark all custom models and typed-models for easier type-checking.

#### Bugfixes

1. 🪲 Mini bug, in some cases SysData didn't return a needed guid. This affected sharing field definitions.
1. 🪲 Fix extension release notes were not showing up.

#### Toolbars

1. ⏯️ Toolbars now show dual-icons with the custom icon and the action; but developers can reconfigure what should happen in the ToolbarApi.
1. ⏯️ Toolbar API now has a new `Branch()` method to create conditional branches for toolbars.
1. ⏯️ Toolbar Metadata now allows the same configuration to be used for many buttons, making it easier to use icons.

#### Oqtane 🩸

1. 🩸 Support for Oqtane full-text search using the same mechanism as DNN.

#### Tutorial Enhancements

1. All dynamic tutorials were removed / updated to typed.
1. All bad-practices such as `CreateInstance()` or `GetCode()` were removed.
1. All API samples were moved to AppCode.
1. New ADAM tutorials added.

#### Internal and Code Hygiene

1. AppsCache and Web Farm Cache now use newer DI mechanisms.
1. Drop exotic DI implementation pattern which was similar to Keyed Services.
1. Drop user name in generated code files to reduce git-changes for otherwise non-changing files.
1. Improve code internals so all services are not HTTP aware, but only convert to real downloads or http-errors at the edge.
1. Order stream names in query designer.
1. Updated a lot of dependencies; especially .net core dependencies reporting issues

[!include["Breaking Changes"](./_brc00.00.md)]
