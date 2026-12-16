---
description: "Best practices when authoring or modifying managed C# code, ViewModels, and related components in projects using the ArcGIS Pro SDK for .NET"
applyTo: "**/*.cs,**/*.csproj,**/*.xaml,**/*.daml"
license: Apache-2.0
metadata:
  author: Esri, Inc.
---

<!--
Copyright 2026 Esri
 
Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at
 
    https://www.apache.org/licenses/LICENSE-2.0
 
Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# ArcGIS Pro SDK Best Practices (Managed C#)

Use these rules and guidance when authoring or modifying related C# code in ArcGIS Pro SDK extensibility projects.

This bundled reference is adapted from the standalone best-practices document originally marked 1.0.3. Its metadata version identifies this bundled adaptation.

For all patterns, use the applicable design, dependency, example-verification, and general async guidance. Desktop-specific examples apply only where the host and APIs support them: do not import Desktop APIs into CoreHost or Plugin Datasources. Verify the target host's documented thread and lifetime contracts.

The original best-practices sections are organized by task: [dependency and scope](#dependency-and-scope-audit), [design and method design](#core-design-rules), [Desktop threading and async](./desktop-threading.md), [background tasks](./desktop-background.md), [modal UI and row events](./desktop-row-events.md), [cancellation and progress](./desktop-progress.md), and [WPF collection synchronization](./wpf-collections.md).

## Authoritative Resources
- https://raw.githubusercontent.com/github/awesome-copilot/main/instructions/csharp.instructions.md
- https://raw.githubusercontent.com/github/awesome-copilot/main/instructions/dotnet-wpf.instructions.md
- https://github.com/Esri/arcgis-pro-sdk/wiki/
- Use version-matched SDK contracts for API availability, signatures, permitted threads and supported behavior. Apply these best practices to implementation choices within those contracts, ahead of sample style and generic C#/WPF advice. Disclose unresolved conflicts rather than substituting an invalid API use.

## Example Verification

- Treat official ArcGIS Pro SDK samples and snippets as starting points, not proof that an implementation is correct for the current SDK version or repository standards.
- Before sharing adapted code, verify API signatures, SDK and .NET version compatibility, thread affinity, async flow, application-context capture, null handling, and DAML or add-in wiring.
- When source code conflicts with these practices, follow these practices and explain any material correction rather than reproducing the source defect.

## Dependency and Scope Audit

- Before sharing C#, resolve every referenced identifier to a declaration in the delivered code, a typed parameter, a confirmed existing member, a verified SDK/framework symbol, or an explicitly identified enclosing scope. Naming an object in narrative context establishes a dependency, not a declaration in the returned code.
- Expose caller-supplied dependencies through typed parameters or confirmed project members; preserve host-required signatures and caller ownership. If acquiring an object requires an unspecified selection or integration decision, ask a focused question rather than inventing a replacement object, arbitrary first match, or dummy value merely to compile.
- For an explicitly requested insertion fragment or a supplied method/callback body, identify the enclosing scope, required input names/types, file-scope imports and thread contract. A structural compile harness may provide those declared inputs and the required container/references; it must not conceal omitted dependencies in a delivered callable implementation, add missing imports, alter API arguments or supply hidden workflow behavior.
- Perform this audit even for poor, ambiguous or misleading prompting and uncompiled examples. Correct known compiler defects before sharing and compile the delivered form in its stated target/scope when possible. If verified compilation is an explicit delivery requirement and cannot be established, state the blocker and withhold the implementation; an illustrative label is not compliance with that requirement.

## Core Design Rules

- Keep implementation code small, coherent, and hard to misuse.
- Design custom types/members around one clear responsibility.
- Keep method names verb-first and property/type names noun/adjective-based.
- Name Boolean properties using an affirmative prefix such as Is, Has, Can, or Should. This prefix convention does not apply to local variables, parameters, fields, or tuple elements; use clear, descriptive names for those identifiers. Preserve externally required member names.
- Prefer `ArcGIS.Core.Geometry` types for geometry operations and custom method contracts unless an ArcGIS Pro API specifically requires a CIM geometry representation.
- Throw managed, specific exceptions with actionable messages.
- Document thread-affinity requirements explicitly where applicable.
- Favor verified API-safe patterns from official snippets when multiple approaches are possible.
- Keep DAML declarations and code-behind synchronized, including IDs, classes, captions, tooltips, and conditions.

## Custom Synchronous and Asynchronous Method Design

Apply the MCT, `QueuedTask`, and `MapView` bullets and example below only to supported Desktop hosts; the general method-design rules also apply to other patterns.

- For reusable workflows, default to named methods with typed parameters for caller-supplied inputs. Describing values as "supplied" or "caller-owned" specifies dependencies and ownership, not a request for a body-only fragment. Preserve host-required signatures and explicitly requested output forms.
- Deliver a body-only insertion fragment when explicitly requested or when modifying a supplied method or callback. State its required enclosing method/thread context and which inputs must already be in scope; do not invent declarations or replacement values for caller-owned objects.
- Write synchronous methods for work that is naturally synchronous, especially small utility and helper functions.
- Prefer synchronous core methods for naturally synchronous ArcGIS Pro APIs, especially MCT-bound workflow steps that must execute sequentially.
- Prefer to consolidate the synchronous methods that comprise an MCT-bound ArcGIS Pro workflow into a single `QueuedTask` call. Implement a separate asynchronous method to wrap the `QueuedTask` when useful. That task-returning wrapper can be called and awaited from the UI thread, for example within a button `OnClick()` handler.
- Do not expose a synchronous alternative for naturally asynchronous I/O merely to offer both forms.
- Do not start asynchronous work from a synchronous method and then block on or abandon it.
- Give custom task-returning methods the `Async` suffix and return `Task` or `Task<T>`. Preserve names required by overrides or interfaces. Avoid `async void` except for top-level event handlers.
- Handle exceptions within `async void` event handlers because callers cannot await them or catch their exceptions.
- When an asynchronous wrapper is required for synchronous MCT-bound work, consider implementing and testing the synchronous core method first.

```cs

  // This synchronous core method must be called on the QueuedTask.
  public static SelectionSet SelectFeaturesWith2DViewExtent(
      MapView mapView,
      double ratio,
      bool asRatio)
  {
      Envelope selectionExtent = mapView.Extent.Expand(ratio, ratio, asRatio);
      return mapView.SelectFeatures(selectionExtent);
  }
  
  // This wrapper can be called and awaited from the UI thread.
  public static Task<SelectionSet> SelectFeaturesWith2DViewExtentAsync(
      MapView mapView,
      double ratio,
      bool asRatio)
  {
      ArgumentNullException.ThrowIfNull(mapView);

      return QueuedTask.Run(
          () => SelectFeaturesWith2DViewExtent(mapView, ratio, asRatio));
  }
```

### Return Types from Asynchronous Methods

- Do return `Task` or `Task<T>` from asynchronous methods. 
- Avoid returning void unless it is from a top-level event handler. Methods returning `void` cannot be awaited.
- Use another awaitable return type only when an API or established project convention requires it.

### Blocking When Async/Await Cannot be Used

- Prefer to eliminate the need for synchronous blocking entirely.
- Prefer to refactor asynchronous properties into methods.
- Prefer to refactor asynchronous constructors to put asynchronous code into separate initialization methods.
- Do not prescribe a general blocking recipe. Any unavoidable blocking must be reviewed for synchronization-context, UI-thread, MCT-affinity, deadlock, and thread-pool starvation risks.
- Never wrap MCT- or UI-bound work in `Task.Run` to make synchronous blocking appear safe.
