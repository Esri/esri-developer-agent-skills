# ArcGIS Pro SDK implementation patterns

Read only the sections relevant to the selected pattern or requested work.

## Add-ins and Managed Configurations

The module is the lifecycle and composition point. Add-ins can defer loading until a feature is invoked; Managed Configurations are force-loaded for startup customization.

A Managed Configuration is packaged as `.proConfigX`, installed with `RegisterAddin.exe`, and explicitly activated. Only one can run per Pro session. Use `/config:<ConfigurationName>` or the supported registry setting; `HKLM\Software\ESRI\ArcGISPro\Settings\ConfigurationName` overrides the command line when set. Retain `<PackageType>Configuration</PackageType>` and the ConfigurationManager registration.

A Configuration can implement startup, database-update, start-page, quick-access-toolbar, and role-based UI behavior through `ConfigurationManager`. Preserve existing module, namespace, assembly, manager, and DAML registrations unless replacement is requested.

## DAML and declarative UI

- Add-in and Managed Configuration UI declarations belong in `Config.daml`: modules, tabs and groups, buttons, tools, menus, galleries, dock panes, conditions, and states.
- Declare each element once with `id` and reuse it with `refID`; duplicate declarations are errors and IDs are case-sensitive. Reuse built-in IDs and declarations where appropriate.
- Resolve built-in IDs, declaration types, owners, and `className` values from the project, installed SDK resources, or official documentation; report missing evidence rather than guessing. New implemented controls need matching code; references to built-in controls do not.
- Distinguish a control's definition from its placement. Resolve `updateModule` to the actual owning module and preserve required cross-module dependencies. Delete only the intended placement or registration; deleting a shared control can affect other UI.
- Treat `placeWith` as a sibling ordering anchor, not an owner. Preserve ordering, separators, and other supported placement attributes.
- Menus, context menus, and side-pull submenus cannot contain actual tool implementations; use supported control references and hosts.
- A managed Configuration requires exactly one `<Configuration>` section with one `<ConfigurationManager>` whose `className` resolves to a class derived from `ArcGIS.Desktop.Framework.Contracts.ConfigurationManager`.
- Add-ins cannot modify the Quick Access Toolbar. A Managed Configuration can customize it through `ConfigurationManager.OnCreateQuickAccessToolbar`.
- Keep IDs, implementation classes, captions, tooltips, conditions, and code-behind synchronized. Use conditions and states for declarative visibility and enablement; conditions cannot be used inside WPF implementations hosted by controls or dock panes.
- At startup, DAML insert, update, and delete contributions are combined into an in-memory UI registry. Here "transactional" does not promise atomic all-or-nothing processing, database rollback, or the editing undo model. DAML does not implement the workflow. Item generation applies only to Add-in and Managed Configuration projects. Plan complete code-and-DAML wiring before the required confirmation.
- Ordinary generated buttons use `GenericButtonRed16` and `GenericButtonRed32`; never use `AddInDesktop16` or `AddInDesktop32` as item images or copy package branding into item declarations.

## CoreHost

- CoreHost is a standalone host for supported `ArcGIS.Core` geodatabase and geometry APIs, not a host for Pro UI, modules, or DAML. Do not assume Desktop application APIs are available.
- Target x64 and mark the entry point `[STAThread]`. For the SDK's forward-compatibility assembly-resolution pattern, resolve the Pro installation and register `AppDomain.CurrentDomain.AssemblyResolve` before invoking a separate Pro-dependent bootstrap method. That method calls `Host.Initialize()` before creating ArcGIS.Core objects. Initialization checks the environment and licensing; stop with a nonzero exit code if it fails.
- For that pattern, set Copy Local to No and Specific Version to blank/No for `ArcGIS.Core.dll` and `ArcGIS.CoreHost.dll`. Restrict the resolver to Pro assemblies and resolve them from `<InstallDir>\bin\<AssemblyName>.dll` when present. Follow the [CoreHost assembly-resolving guide](https://github.com/esri/arcgis-pro-sdk/wiki/ProConcepts-CoreHost#assembly-resolving) for the target SDK version.
- CoreHost is not the Desktop MCT model. Verify the targeted CoreHost SDK's thread and lifetime contracts. Dispose data objects on the appropriate thread.

## Plugin Datasource

- A Plugin Datasource integrates a custom read-only data source into the Geodatabase. It is non-visual: implement supported `ArcGIS.Core` contracts, not Desktop UI or DAML; use a separate Add-in or Configuration for UI.
- Package as `.esriPlugin`. The `Config.xml` `<PluginDatasource>` identifier must match `PluginDatasourceConnectionPath.PluginIdentifier`; it is not shown in Add-in Manager.
- Implement table and cursor behavior according to the SDK and data-format contracts. Combined ObjectID, where-clause, and spatial filters must return their intersection.
- Verify read behavior, schema, geometry, spatial reference, cursor lifecycle, and filter combinations. Do not assume write support or unrestricted Geodatabase behavior.

## Pattern-specific validation

Validate applicable DAML and `Config.xml` schemas and their correspondence with code. For Configurations check manager registration, packaging, activation, and the one-configuration limit. For CoreHost check assembly resolution and initialization order. For Plugin Datasources check identifiers and combined filters. Exercise the relevant workflow in a compatible Pro or CoreHost environment when possible and report what was not run.
