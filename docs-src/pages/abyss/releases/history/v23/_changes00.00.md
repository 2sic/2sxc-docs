
### 2sxc v23.00.00 (2026-12-18)

#### Highlights

<!-- 1. 💃🏼 Models API
1. New App Extension **vCard**
1. Linux support for Oqtane
1. Container support for Oqtane
1. ImageFlow v2.3.1-RC01 now with new `c=x1,y1,x2,y2` and `c.gravity=x,y` crop option for ImageFlow - see [docs](https://github.com/imazen/imageflow/issues/602)
1. Minimum DNN ☢️ now v10.01.00; .net 4.8 (from 4.7.2)
1. Minimum Oqtane ☢️ now v10.02.00 to support multi-language, but we recommend the latest version of Oqtane -->

#### Other


#### Copilot Enhancements ✈️

<!-- 1. ✈️ Data Copilot should not generate Ephemeral fields
1. ✈️ Data Copilot better detects entity-fields and the expected data type within
1. ✈️ Data Copilot auto-generate models on changes (WIP / BETA) - ATM for changes in ContentType (like name) and for changes in field names -->

#### App Enhancements

<!-- 1. Changed all apps to build with Vite -->

#### Bugfixes

<!-- 1. 🪲 Quick-Dialog had timing issues, so it sometimes didn't appear as expected -->

#### Toolbars

<!-- 1. ✏️ Improve icon assignment - especially for entity-fields with multiple target types to pick up the right one from the configurations -->

#### DNN ☢️

<!-- 1. Performance improvements loading Razor; we discovered a piece of code reviewing all registered assemblies during page load which we could reduce to once per system start. -->

#### Oqtane 🩸

<!-- 1. 🩸 Support the new Multi-Language system of Oqtane (note that it's still very buggy, because the Oqtane implementation is buggy) -->

#### Tutorial Enhancements

1. All dynamic tutorials were removed / updated to typed.
1. All bad-practices such as `CreateInstance()` or `GetCode()` were removed.
1. All API samples were moved to AppCode.
1. New ADAM tutorials added.

#### Internal and Code Hygiene

<!-- 1. Entity Framework: Disabled MARS (Multiple Action Result Sets) -->


[!include["Breaking Changes"](./_brc00.00.md)]
