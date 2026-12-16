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

# Modal UI and row events

Apply Desktop APIs only in supported hosts; follow version-matched SDK contracts.

## Modal UI and Row Event Guidance

- Do not show modal message boxes, modal dialogs, or other potentially blocking UI from inside a `QueuedTask.Run` lambda.
- Do not show modal UI within event handlers for `ArcGIS.Desktop.Editing.Events.RowCreatedEvent`, `ArcGIS.Desktop.Editing.Events.RowChangedEvent`, or `ArcGIS.Desktop.Editing.Events.RowDeletedEvent`.
- Modal UI that waits for user dismissal can block ArcGIS Pro or hang the edit and event-processing pipeline in these contexts.
- Collect the required result or status inside a queued operation. After the awaited `QueuedTask.Run` completes, show modal UI only from the UI thread; dispatch explicitly when the caller is not already on that thread.
- Row-event callbacks already execute on the QueuedTask during an edit operation. Do not dispatch modal UI from the callback. Defer arbitrary user interaction until both the callback and edit pipeline have completed, using an appropriate later workflow or event such as `EditCompletedEvent`.
- Use the row-event argument's `CancelEdit` API when the supported edit-cancellation prompt is the intended behavior; do not replace it with a custom modal dialog.
- Keep row-event handlers short and non-blocking; defer user interaction and other work that can wait, re-enter Pro, or depend on the event pipeline completing.

