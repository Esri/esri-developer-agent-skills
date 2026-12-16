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

# WPF collection synchronization

Apply Desktop APIs only in supported hosts; follow version-matched SDK contracts.

## WPF ObservableCollection Thread Synchronization Rules

When writing code that updates an `ObservableCollection<T>` bound to a WPF UI element from background threads, follow these mandatory steps to avoid `NotSupportedException` and race conditions:

1. **Setup Registration:**
   - Define a dedicated synchronization lock object (e.g., `private readonly object _collectionLock = new();`) alongside your `ObservableCollection<T>`.
   - Register the collection during initialization on the UI thread using `BindingOperations.EnableCollectionSynchronization(CollectionInstance, _collectionLock);`.

2. **Mandatory Synchronization of Access:**
   - Enabling synchronization does **not** make the collection thread-safe automatically. 
   - Synchronize **all application access**, including enumeration, reads, and mutations, with the registered mechanism.
   - Wrap every mutation (add, remove, clear, insert) in a matching `lock (_collectionLock)` block, regardless of whether it occurs on the MCT, a background thread, or the UI thread.
   - Use the EXACT SAME lock object instance that was passed to `EnableCollectionSynchronization`.

3. **Performance Best Practices:**
   - Never perform blocking, heavy, or long-running operations (such as geodatabase queries, file I/O, or network requests) inside the `lock` block. 
   - Fetch data or perform heavy lifting first, and then lock only for the brief moment the collection is mutated.

The following ViewModel example is illustrative: `GetNewParcelId` is a project-specific dependency that must be supplied by the enclosing implementation.

```cs
using System;
using System.Collections.ObjectModel;
using System.Windows.Data;
using System.Threading.Tasks;
using ArcGIS.Desktop.Framework.Contracts;
using ArcGIS.Desktop.Framework.Threading.Tasks;

public class Dockpane1ViewModel : DockPane
{
    // 1. Define the collection and the lock object
    private readonly object _parcelIdsLock = new();

    public Dockpane1ViewModel()
    {
        // Register synchronization on the UI thread during view-model initialization.
        BindingOperations.EnableCollectionSynchronization(
            ParcelIds,
            _parcelIdsLock);
    }   
	
	/// <summary>
    /// Gets the list of current parcel IDs.
    /// </summary>
    /// <remarks>Bound to the WPF UI for displaying the list of parcel IDs.</remarks>
    public ObservableCollection<string> ParcelIds { get; } = new();

    // Invoked whenever a new parcel ID is available.
    private Task AddParcelIdOnUpdateAsync()
    {
        return QueuedTask.Run(() =>
        {
            var parcelId = GetNewParcelId();

            lock (_parcelIdsLock)
            {
                ParcelIds.Add(parcelId);
            }
        });
    }
}
```

