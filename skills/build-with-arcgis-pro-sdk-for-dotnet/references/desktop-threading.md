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

# Desktop threading and async workflows

Apply Desktop APIs only in supported hosts; follow version-matched SDK contracts.

## Threading and QueuedTask Guidance

- Do not show modal UI inside a queued lambda or row-event callback; see [modal UI and row events](./desktop-row-events.md).
- Respect ArcGIS Pro threading rules. Use `ArcGIS.Desktop.Framework.Threading.Tasks.QueuedTask.Run` for work that must execute on the Main CIM Thread (MCT), or call it directly when already on the MCT. A synchronous public SDK method verified to have no thread affinity may run on any chosen thread, including the UI thread or MCT; do not infer affinity from synchronous syntax or class membership.
- Use `QueuedTask.Run` for ArcGIS Pro SDK operations that require the MCT when the caller is not already there. Avoid using it as a general-purpose replacement for `Task`; this does not prohibit thread-neutral synchronous SDK calls inside a queued workflow. They may stay with MCT-required calls to simplify the workflow, or the entire workflow may remain on the UI thread when every operation permits it. Do not require a necessity/breadth justification for queueing thread-neutral calls, force them onto the MCT, prohibit queueing them, or require extracting them into another execution phase.
- Follow each API's documented permitted threads, including MCT-bound application or CIM state changes, WPF-bound UI changes and asynchronous API entry points. Verified thread-neutral synchronous calls have no affinity requirement to enforce; unknown affinity is not proof of thread neutrality. Verify individual members, including those on `ArcGIS.Core.Parcels.ParcelUtilities`, rather than treating an entire class or namespace as thread-neutral. UI responsiveness, synchronization, resource ownership and modal-UI restrictions remain separate obligations.
- Never alter ArcGIS Pro application state from an arbitrary thread.
- Use normal `Task`-based APIs for asynchronous I/O that does not involve ArcGIS Pro APIs. Use `Task.Run` only for suitable CPU-bound work that does not require the UI thread, MCT, COM compatibility, or Pro-managed background threads.

```cs
   var data = await httpClient.GetFromJsonAsync<MyData>(uri);

   await QueuedTask.Run(() =>
   {
       ApplyDataToMap(data); // Requires the MCT.
   });
```
   
- Keep UI-specific interaction on the UI thread and avoid blocking work there.
- ArcGIS Pro SDK methods documented as callable from the UI thread may be invoked there and awaited. Follow any narrower thread requirement in the API reference.
- Do not use `Task.Result` or `Task.Wait` on the UI thread.
- If a method has no `await`, omit the `async` modifier and return the task directly when appropriate.
- Use `QueuedTask.OnGUI` and `QueuedTask.OnWorker` when thread validation is necessary; do not use them as a substitute for following documented API thread-affinity requirements.
- Treat deadlocks and blocking async misuse paths as implementation defects to fix.

## Async Workflow Guidance

- ArcGIS Pro workflows are usually sequential; execute a related MCT-bound workflow as a unit rather than queueing every individual API step.
- Await asynchronous API calls to establish step ordering.
- Avoid repetitive QueuedTask calls when multiple SDK operations should execute together as a single workflow.
- Avoid nested QueuedTask calls when multiple SDK operations should execute together as a single workflow.
- Prefer one consolidated QueuedTask.Run per workflow segment rather than many small queued calls.

```cs

// Illustrative pseudocode.
// Avoid this:
await QueuedTask.Run(() =>
{
  method1(...);
});

await QueuedTask.Run(() =>
{
  method2(...);
});

await QueuedTask.Run(() =>
{
  method3(...);
});

// Avoid nested queued tasks:
await QueuedTask.Run(async () =>
{
  method1(...);
  await QueuedTask.Run(async () =>
  {
     method2(...);
	 await QueuedTask.Run(() =>
     {
       method3(...);
     });
  });
});

// Prefer this:
await QueuedTask.Run(() =>
{
  method1(...);
  method2(...);
  method3(...);
});
```

- Do not assume ArcGIS Pro application state or context will remain unchanged while queued or background work is waiting to start.
- Capture and validate required application context, such as `MapView.Active`, before invoking the queued-task lambda. `Project.Current` is session-stable and may be referenced directly without capture, null checking or identity revalidation; this exception does not extend to mutable project contents or waive API thread affinity.

The [API reference](https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/topic9215.html) says the property updates when another project is opened or created. The session-stability guidance applies within a project session; opening another project requires the prior session to close.

```cs
// Map workflow: capture the active map view before entering QueuedTask.Run.
var mapView = MapView.Active;
if (mapView == null)
  return;

await QueuedTask.Run(() =>
{
  mapView.SelectFeatures(mapView.GetExtent());
});
```

```cs
// Layout workflow: use this separately when a layout view is active.
var layoutView = LayoutView.Active;
if (layoutView == null)
  return;

await QueuedTask.Run(() =>
{
  var mapFrame = layoutView.Layout
    .GetElements()
    .OfType<MapFrame>()
    .FirstOrDefault();
});
```

- Mark calling methods async when using await.
- Await asynchronous API calls to preserve the intended operation order without blocking.

```cs
protected override async void OnClick()
{
  var mapView = MapView.Active;
  if (mapView == null)
    return;

  var values = new[] { "TerritorialStats_3", "NEW_SELECTION", "name = 'Kent CC'" };

  try
  {
    // Preserve ordering without blocking the UI.
    await Geoprocessing.ExecuteToolAsync("SelectLayerByAttribute_management", values);

    // Use the captured view rather than reacquiring application context after await.
    await mapView.ZoomToSelectedAsync(TimeSpan.FromSeconds(3));
  }
  catch (Exception exception)
  {
    HandleErrorOnUiThread(exception);
  }
}
```

- Avoid putting QueuedTask.Run inside tight loops when the loop body can be moved into one queued lambda block.

```cs
// Avoid repeatedly entering the MCT for each item.
foreach (var itemId in itemIds)
{
  await QueuedTask.Run(() => ProcessItem(itemId));
}

// Prefer acquiring and processing MCT-bound objects in one queued operation.
await QueuedTask.Run(() =>
{
  foreach (var itemId in itemIds)
  {
    ProcessItem(itemId);
  }
});
```

- Prefer using `await` when assigning the result of an asynchronous operation.
- Avoid fire-and-forget work unless it is explicitly required and failures are observed or reported.
- Avoid using `Task.Result` or `Task.Wait` on the UI thread.

### Exception Handling

- Use `try`/`catch` around awaited calls for normal exception handling.
- Catch exceptions inside a queued lambda only when they can be fully handled there without UI interaction. Otherwise, allow them to propagate to the awaiting caller.
- Await `QueuedTask.Run` or `BackgroundTask.Run` to catch an exception outside the lambda.

```cs
try
{
  await QueuedTask.Run(() => PerformMctWork());
}
catch (ArgumentNullException exception)
{
  HandleErrorOnUiThread(exception);
}

await QueuedTask.Run(() =>
{
  try
  {
    PerformRecoverableMctWork();
  }
  catch (InvalidOperationException exception)
  {
    LogWorkerSafeError(exception);
  }
});
```

- Test error scenarios carefully because exception behavior differs between blocking and asynchronous patterns, such as `Task.Wait`, `Task.Result`, and `await`.
  
### Invoking UI Updates

- Use the ArcGIS Pro application dispatcher, `FrameworkApplication.Current.Dispatcher`, to invoke WPF-bound UI updates.

```cs
var dispatcher = FrameworkApplication.Current.Dispatcher;
```

 - Prefer `Dispatcher.BeginInvoke` over `Dispatcher.Invoke` when the caller does not need to block.
 - Use `Dispatcher.CheckAccess()` to determine whether dispatch is required.
 - Observe the returned `DispatcherOperation` when completion or error handling matters.

```cs
private void UpdateProgress(int progress, string message)
{
    ProgressValue = progress;
    ProgressMessage = message;
    NotifyPropertyChanged(nameof(ProgressValue));
    NotifyPropertyChanged(nameof(ProgressMessage));
}

public Task UpdateProgressAsync(int progress, string message)
{
    return RunOnUIThreadAsync(() => UpdateProgress(progress, message));
}
```

- Consider implementing a utility method that returns a task so callers can observe completion and exceptions:

```cs
public Task RunOnUIThreadAsync(Action action)
{
    ArgumentNullException.ThrowIfNull(action);

    var dispatcher = FrameworkApplication.Current.Dispatcher;
    if (dispatcher.CheckAccess())
    {
       action();
       return Task.CompletedTask;
    }

    return dispatcher.BeginInvoke(action).Task;
}

await Module1.Current.RunOnUIThreadAsync(
    () => UpdateProgress(50, "Working..."));
```

