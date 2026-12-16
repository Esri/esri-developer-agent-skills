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

# Cancellation and progress

Apply Desktop APIs only in supported hosts; follow version-matched SDK contracts.

## Cancellation and Progress
- Use `ArcGIS.Desktop.Framework.Threading.Tasks.ProgressorSource` and `ArcGIS.Desktop.Framework.Threading.Tasks.CancelableProgressorSource` to show a visual dialog for MCT process progress.
- Progress can be supplied to any `QueuedTask.Run` operation, including operations that may finish quickly.
- Set `delayedShow: true` when creating a progressor source unless immediate display is specifically required. ArcGIS Pro's internal delayed-show heuristic suppresses the progress dialog when an operation completes quickly, preventing flashing or unnecessary visual noise.
- These framework progressors are for `QueuedTask`. Use `BackgroundProgressorSource` for `BackgroundTask`, and use the progress mechanism appropriate to other task-based APIs.

```cs
//delayedShow = true to avoid showing progress if the operation is too short and would 'flash' or add 'noise'...
using (var ps = new ProgressorSource("Doing my thing...", true))
  await RunProgressAsync(ps);

// Progress dialogs do not appear while running in the debugger.
public Task RunProgressAsync(ProgressorSource ps)
{
  return QueuedTask.Run(
    () => PerformMctWork(),
    ps.Progressor);
}

public Task RunProgressAsync2(ProgressorSource ps, uint max = 100, uint step = 10)
{
  //Increment progress while doing work...
  ps.Progressor.Max = max;
  ps.Progressor.Value = 0;

  return QueuedTask.Run(() =>
  {
    while (ps.Progressor.Value < ps.Progressor.Max)
    {
      PerformMctWorkStep();
      ps.Progressor.Value = Math.Min(ps.Progressor.Value + step, ps.Progressor.Max);
      ps.Progressor.Status = "Status " + ps.Progressor.Value;
      ps.Progressor.Message = "Message " + ps.Progressor.Value;
    }
  }, ps.Progressor);
}

```

- Use `CancelableProgressorSource("Show this message while working", "show when cancelled", true)` for cancelable progress.
- Use `CancellationTokenSource` for cooperative cancellation when a visual cancelable progress dialog is not required, and pass its token through the operation chain.
- `QueuedTask.Run` does not provide an overload that accepts a `CancellationToken` directly. Capture the token in the queued lambda and check it during cancellable work.
- Check token state in long-running loops and throw `OperationCanceledException` when canceling.
- Dispose or replace canceled token sources; do not reuse a canceled source.

```cs

using (var cps = new CancelableProgressorSource("Doing my thing...", "Cancelled", true))
  await RunCancelableProgressAsync(cps, 10);
		
// Progress dialogs do not appear while running in the debugger.
public Task RunCancelableProgressAsync(CancelableProgressorSource cps, int stepCount)
{
  return QueuedTask.Run(() =>
  {
    cps.Progressor.Max = (uint)stepCount;
    while (cps.Progressor.Value < cps.Progressor.Max)
    {
      cps.Progressor.CancellationToken.ThrowIfCancellationRequested();

      PerformMctWorkStep();
      cps.Progressor.Value += 1;
      cps.Progressor.Status = "Status " + cps.Progressor.Value;
      cps.Progressor.Message = "Message " + cps.Progressor.Value;
    }
  }, cps.Progressor);
}
```

- Use `Progressor.None` or `CancelableProgressor.None` when visual progress/cancel is not needed.

```cs
using var cancellationSource = new CancellationTokenSource();

try
{
  await RunCancelableMctWorkAsync(cancellationSource.Token);
}
catch (OperationCanceledException)
{
  // Cancellation is an expected completion path.
}

public Task RunCancelableMctWorkAsync(CancellationToken cancellationToken)
{
  return QueuedTask.Run(() =>
  {
    while (HasMoreWork())
    {
      cancellationToken.ThrowIfCancellationRequested();
      PerformMctWorkStep();
    }
  });
}

// The owning UI or lifecycle code can request cancellation with:
// cancellationSource.Cancel();
```
