---
name: build-with-arcgis-pro-sdk-for-dotnet
description: "Use for all ArcGIS Pro SDK for .NET code generation, implementation, modification, review, debugging, explanation, and validation, including C#, WPF/XAML, DAML, project files, snippets, and examples. Covers Add-ins, Managed Configurations, CoreHost, Plugin Datasources, project setup, threading, geodatabase and geometry APIs, maps, editing, and version compatibility. Do not use for standalone ArcGIS Maps SDK for .NET applications."
license: Apache-2.0
---

# Build with ArcGIS Pro SDK for .NET

Use this skill for work targeting the ArcGIS Pro SDK. Add-ins and Managed Configurations extend ArcGIS Pro; CoreHost is a standalone host for supported Pro SDK APIs. The ArcGIS Maps SDK for .NET is a different product: use its skill for standalone mapping applications that do not target the Pro SDK.

## Application requirements

If requirements are unclear, use `gather-arcgis-application-requirements` when available; otherwise clarify the necessary requirements directly. Reuse decisions already confirmed. Determine the task, target Pro version, project pattern, and relevant existing project context without repeating intake.

## Authentication

When authentication is unresolved or the task involves sign-in, credentials, portals, or secured services, refer to `follow-arcgis-authentication-patterns`. Reuse confirmed requirements and existing authentication patterns. If the skill is unavailable, inspect the project for existing patterns; if none are found, query the Esri MCP server for authentication guidance. Do not start an authentication interview for a confirmed local-only task with no identity requirements; Pro licensing is a separate concern.

## Patterns and guidelines

Choose the lightest pattern that fits:

- **Add-in:** Pro UI and workflow extensions, including buttons, tools, menus, dock panes, and DAML states.
- **Managed Configuration:** Add-in extensibility plus startup and application UI customization.
- **Plugin Datasource:** Read-only integration of a custom data source with the Pro Geodatabase.
- **CoreHost:** Standalone processes using supported geodatabase and geometry APIs, without Pro UI.

Do not use CoreHost or Plugin Datasource for ribbon, dock-pane, or other Pro UI work. If the pattern is unclear, clarify it before implementation.

## Reference loading

Load only the applicable references and sections:

- For pattern selection or implementation, DAML, packaging, activation, or host-specific validation, read the matching sections of [implementation patterns](./references/implementation-patterns.md).
- For authoring, modifying, reviewing, debugging, or explaining managed C# or related components, read the applicable sections of [best practices](./references/arcgis-pro-sdk-best-practices.instructions.md), including the dependency and scope audit for delivered code. Follow its host-applicability guidance; do not apply Desktop-only APIs or workflows to CoreHost or Plugin Datasources.
- For Add-in or Configuration work involving thread affinity, queued tasks, async workflows, or UI dispatch, read [Desktop threading](./references/desktop-threading.md).
- For `BackgroundTask` or non-modal background progress, read [background tasks](./references/desktop-background.md). For modal UI or row events, read [modal UI and row events](./references/desktop-row-events.md). For queued-task cancellation or progress, read [cancellation and progress](./references/desktop-progress.md).
- For WPF-bound collections accessed across threads, read [WPF collection synchronization](./references/wpf-collections.md).
- When generating code, adapting, retrieving, or validating examples or snippets, or when verified compilation is requested, read [code examples](./references/code-examples.md). For C#, XAML, or DAML examples, also apply the relevant best-practices sections.

Use version-matched SDK contracts for API availability, signatures, permitted threads, and supported behavior. Apply best practices within those contracts, ahead of sample style and generic C#/WPF advice; disclose unresolved conflicts. Shared skill and MCP directions are workflow routing, not SDK API contracts.

## Implementation and confirmation

Default to explanation only for pattern, architecture, and implementation-approach questions; explicit code requests override that default. Before creating or editing workflow implementation files, including commands, map tools, dock panes, WPF behavior, ribbon/menu items, and DAML wiring, present the intended changes and obtain explicit confirmation.

For new project scaffolding, collect the project pattern, name, destination, Pro version, and any custom output folder, present the proposed project and location, and obtain explicit confirmation before creating files. Do not infer the destination from the skill folder or process working directory.


## Installation and setup

For project creation, toolchain selection, SDK version compatibility, project inspection, or reference repair, read [project setup](./references/project-setup.md).

## How to query documentation

Installing this skill individually does not configure the Esri MCP server for developer documentation. Configure `https://developers-mcp.arcgis.com/mcp` in the client or install the full `arcgis-sdks-and-apis-plugin`.

Use `search_esri_developer_docs` with `pro-sdk` as the `focus_area` and a concise `search_term`; use `fetch_esri_developer_doc` with the selected `url` to retrieve relevant pages. Consult the MCP server before making ArcGIS-specific recommendations. If the focus area is rejected, results are irrelevant, or the server is unavailable, try broader discovery with `developers` when available and consult the official SDK documentation directly. State when MCP verification was unavailable; never imply that a search or fetch succeeded without a result.

## Documentation links

- [ArcGIS Pro SDK documentation](https://pro.arcgis.com/en/pro-app/latest/sdk/)
- [ArcGIS Pro SDK API reference](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/)
- [ArcGIS Pro SDK wiki](https://github.com/Esri/arcgis-pro-sdk/wiki/)
- [ArcGIS Pro SDK snippets](https://github.com/Esri/arcgis-pro-sdk-snippets)
- [ArcGIS Pro SDK community samples](https://github.com/Esri/arcgis-pro-sdk-community-samples)

Match documentation to the target Pro version; do not infer availability in an older release from current documentation.

## Validation process

Confirm the target pattern and version, and apply the relevant project, pattern, and best-practices checks. Verify SDK references, thread contracts, application context, dependencies, async and UI behavior, and configuration wiring where applicable. Build the narrowest affected project and exercise a representative workflow when possible.

Distinguish confirmed behavior from assumptions. State when checks are blocked by missing Pro, SDK, license, credentials, network access, or a suitable environment; never claim an unrun build or runtime succeeded. Follow the example reference's stricter delivery rule when verified compilation is explicitly required.
