
### 2sxc v22.02.00 (2026-11-25)

#### Highlights

1. Support for Oqtane 10.3.1 and Oqtane 11
1. Major internal rework - composition over inheritance
1. Major reduction of internal technical debt for future-proofing and AI preparedness
1. Major improvements in architecture thanks to DI magic (keyed services and context-injection)

#### Major DI Rework

1. Major rework of named services, changing mechanism to use standard Keyed Services
1. Introducing services with override and the new `Ctx<TService>` context-specific injection
1. Dropped exotic `SetInit()`
1. Improved Service Setup around DI
1. Introduced a lot of unit tests around DI and context aware injection

#### Bugfixes

1. 🐞 Deleting elements from a list didn't work in all scenarios
1. 🐞 Field sharing UIs were broken
1. 🐞 Edit UI App settings sometimes not working
1. 🐞☢️ DNN: Fix search integration
1. 🪲 Fix color coding on entity history dialog


#### Oqtane 🩸

1. 🩸 Applied workaround to changes in Oqtane, so it runs on 10.03.01
1. 🩸 Ensure it runs on Oqtane 11

#### Internal and Code Hygiene

1. Rework code, almost no more inheritance - make is easier to understand and preparing for more AI rework
1. ...also for all WebApi Controllers
1. Major rework of context initialization at the "border" so no more magic auto-init (more control)
1. Major rework using `IAppDataContext` and `IAppWorkContext` to more streamline code flow
1. Introducing new `IDataSourceRawProvider` (experimental)
1. Introducing the attribute `[DeprecatedApi]` for docs
1. Clean up code so most logic is in the `Work` DLL and not in WebApi
1. Drop `ResponseMaker` to reduce dependencies on `System.Web` and `HttpContext` in work operations
1. Drop exotic `HttpExceptions` - handle conversion at the border
1. SysData data sources improvements - `ContentTypeField` Raw/Model
1. Improve code of `JsonSerialize` with `setup()`
1. Renamed / moved `IExecutionContext` to be `ICodeContext` and moved down the stack (possible thanks to the `Ctx<T>`)
1. Moving many WebApi controllers from Sxc to Eav to prepare for better standalone integration (into other platforms)
1. SysData for BlockController Apps, ContentTypes, Templates (for view/app selection)
1. Move CreateInstance from ExCtx to DynamicApi
1. Improve models to standardize language handling on models from Entities
1. Move IPagePublishing to Eav under different name
