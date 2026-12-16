# Project setup and validation

Use the target pattern and version when creating, inspecting, or repairing a project. Verify current requirements against the target version's official documentation.

## Intake

- Inspect existing project files and determine the installed or requested ArcGIS Pro version and whether the project is an Add-in, Managed Configuration, CoreHost, or Plugin Datasource.
- ArcGIS Pro 3.3 through 3.6 require .NET 8. Pro 3.7 and later require .NET 10 unless version-specific official documentation states otherwise. Pro 3.7 development in Visual Studio requires Visual Studio 2026 18.4.1 or later and the .NET 10 SDK.
- VS Code is an editor, not the compiler or runtime. Building requires a compatible .NET SDK, C# tooling, SDK references, and a suitable build configuration. The source workspace's VS Code baseline is 1.129 or later, not a universal SDK requirement.
- Preserve compatible target frameworks and reference paths unless an upgrade is requested. Detect the Pro installation and version from registered installation information; do not guess a path or infer Pro's version from the .NET runtime.
- For a new project, confirm its pattern, name, destination, Pro version, and any custom output folder. Do not infer the destination from the skill folder or process working directory. In a multi-root workspace, ask which root owns the project if unclear.

## Existing projects

- Inspect relevant `.csproj`, `.sln`, `Config.daml`, `Config.xml`, and launch configuration files. Preserve unrelated references and launch profiles.
- Verify schema paths, pattern-specific target imports, and `ArcGISPro.exe` launch paths against the installed version.
- In Add-in, Configuration, and Plugin Datasource projects, Pro references normally use `CopyLocal=False` and `Private=False`. Verify the project and do not copy Pro assemblies to the output.
- The maintained Add-in, Configuration, and Plugin Datasource templates import `Esri.ProApp.SDK.Desktop.targets` from the detected Pro installation when that target exists and `Esri.ArcGISPro.Extensions.targets` does not. Preserve the supported existing import; this is not a CoreHost recipe.
- For those maintained templates, check the Windows target framework, `<UseWPF>true</UseWPF>`, `<RuntimeIdentifier>win-x64</RuntimeIdentifier>`, and `<AppendRuntimeIdentifierToOutputPath>false</AppendRuntimeIdentifierToOutputPath>`. Do not blindly apply them to CoreHost or unrelated projects.
- For reference repairs, retain rollback copies and report their location. Never delete them automatically or automatically restore reference changes after a failed build.

## New projects

Use supported SDK templates or available assets for the selected pattern and target version. Generate only the requested project type. If the necessary templates or assets are unavailable, consult official documentation and report the limitation; do not claim to have used unavailable tools.

## Checks

Check resolved SDK references and `HintPath` values, target framework, and applicable pattern-specific properties and schemas. Restore and build the narrowest affected project when possible. Report blocked checks and retained backups; never claim an unrun build or runtime succeeded. Use the implementation-pattern reference for pattern-specific checks.
