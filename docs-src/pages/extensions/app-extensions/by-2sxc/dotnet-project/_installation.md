* [Install DotNet-Project](xref:Catalog.AppExtensions.Project-DotNet){title="icon:puzzle"}
  first install the App Extension
* [](xref:Extensions.AppExtensions.Install.Index){title="icon:journal-arrow-down"} instructions for your first time

Then (updated for v01.00.03)

1. copy the files `app.sln.template` and `app.csproj.template`
    from the `templates` folder to your main app folder (or a specific edition-subfolder)
    and rename them to `app.sln` and `app.csproj` respectively.
1. restart VS Code
1. if VS Code / C# Dev Kit asks which solution to load, choose the correct `app.sln` for the folder you want to work on

> [!NOTE]
> Previously 2sxc app setups contained multiple `.sln` files because the ones in the `template` folder had the final name.
> Previously VS Code / C# Dev Kit should have prompted you to choose one and remember that choice for the workspace.
> If it does not load the correct solution reliably, use the `.NET: Open Solution` command and manually open the root `app.sln`.
>
> But ca. 2026-12 the behavior changed, causing various difficulties loading the code,
> so we renamed the originals to `.template`.
> Note that you can still have multiple `.sln` files in your project,
> but in that case you need to set the correct solution manually
> usually adding a `"dotnet.defaultSolution": "app.sln"` in your workspace settings
> or in the `.vscode/settings.json` file of your project.

That's it - you should now have IntelliSense on all your C# and Razor files.
