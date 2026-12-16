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

# Background tasks

Apply Desktop APIs only in supported hosts; follow version-matched SDK contracts.

## BackgroundTask Guidance

- Use `ArcGIS.Core.Threading.Tasks.BackgroundTask` only for non-modal operations that are suitable for Pro's concurrent background thread pool and compatible with any underlying COM components.
- Treat `BackgroundTask` as a specialized exception, not as a faster or parallel replacement for `QueuedTask`. Most GIS workflows and all MCT-bound application or CIM state mutations belong on the MCT via `QueuedTask.Run`.
- A background operation must not continually read or modify project, map, layer, layout, style, or other application/CIM state. Capture the required input before starting, preferably as immutable values or snapshots; perform MCT-bound reads with `QueuedTask.Run` first.
- Do not write application or CIM state from `BackgroundTask`. Apply computed results afterward in a separate awaited `QueuedTask.Run`.
- Call only ArcGIS Pro APIs documented as thread-safe, free-threaded, or otherwise valid from `BackgroundTask`. `TaskPriority.single` provides a consistent background thread; it does not grant MCT access or make application-state APIs safe.
- Do not require user input, show modal UI, display a modal progress dialog, or disable the entire application while a background operation runs. Use `BackgroundProgressorSource` for non-modal progress and cancellation.
- Assume the UI remains enabled and application state can change at any time. The user may change views or remove data while the task runs. Revalidate context before applying results and cancel or discard stale work.
- Background tasks run concurrently and are not FIFO ordered. Protect shared mutable add-in state with appropriate synchronization, keep critical sections short, and avoid nested `BackgroundTask.Run` calls.
- Await every `BackgroundTask.Run` call so completion, cancellation, and exceptions are observed. Catch `OperationCanceledException` separately when cancellation is expected.

Use a three-phase workflow when background computation starts from or produces ArcGIS Pro state:

```cs
// 1. Capture a stable, immutable input snapshot on the required thread.
var input = await QueuedTask.Run(() => CaptureInputSnapshot());

// 2. Perform independent work without reading or changing Pro application state.
var result = await BackgroundTask.Run(
  TaskPriority.normal,
  () => ComputeResult(input),
  BackgroundProgressor.None);

// 3. Revalidate context and apply the result on the MCT.
await QueuedTask.Run(() => ApplyResultIfStillValid(result));
```

Choose task priority deliberately:

- Use `TaskPriority.normal`, the default, for most moderate or long-running operations and whenever duration is uncertain.
- Use `TaskPriority.high` only for reliably short, CPU-bound operations that perform no I/O.
- Use `TaskPriority.single` only when the operation has a genuine thread-affinity requirement and must use one consistent background thread. Operations submitted with `single` execute sequentially on that background thread.

Use `BackgroundProgressorSource` instead of a progress dialog for cancelable background work:

```cs
// The items must already be immutable values that are safe for background use.
var itemSnapshot = items.ToArray();

using var progressorSource = new BackgroundProgressorSource();
progressorSource.Max = (uint)itemSnapshot.Length;
progressorSource.Message = "Processing items";

try
{
  await BackgroundTask.Run(
    TaskPriority.normal,
    () =>
    {
      var progressor = progressorSource.Progressor;

      foreach (var item in itemSnapshot)
      {
        progressor.CancelToken.ThrowIfCancellationRequested();
        ProcessIndependentItem(item);
        progressor.Value++;
      }
    },
    progressorSource.Progressor);
}
catch (OperationCanceledException)
{
  // Cancellation is an expected completion path.
}
```

Request cancellation from the owning UI or lifecycle code with `progressorSource.CancellationTokenSource.Cancel()`. Do not block while waiting for cancellation to complete.

