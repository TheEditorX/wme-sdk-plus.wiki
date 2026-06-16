WME SDK Plus is organized into modules, each providing a set of related features.

# DataModel.BigJunctions
Provides methods for managing junction boxes.

> [!NOTE]
> This module might cause XHR to be rebinded and show all network requests as they're coming from your script.
> To understand the actual source of the network request, hover the mouse over the initiator to reveal the complete call stack for this request.

- `sdk.DataModel.BigJunctions.addBigJunction(properties)`: Adds a new junction box. Returns the ID of the newly created Junction Box.
  - Available `properties`:
    - `geometry` - Required. A GeoJSON Polygon representing the Junction Box. Nodes within that geometry will be added to the Junction Box.
- `sdk.DataModel.BigJunctions.deleteBigJunction(properties)`<sup>[WME SDK+ 1.4]</sup>: Deletes a big junction.
  - Available `properties`:
    - `bigJunctionId` - Required. The ID of the big junction to be updated.
- `sdk.DataModel.BigJunctions.updateBigJunction(properties)`<sup>[WME SDK+ 1.4]</sup>: Update an existing big junction.
  - Available `properties`:
    - `bigJunctionId` - Required. The ID of the big junction to be updated.
    - `name` - New name for the big junction.
- `sdk.DataModel.BigJunctions.updateAddress(properties)`<sup>[WME SDK+ 1.4]</sup>: Update an existing big junction address.
  - Available `properties`:
    - `bigJunctionId` - Required. The ID of the big junction to update the address for.
    - `cityId` - An id of the city for the big junction.


# DataModel.MapComments
Provides methods for working with map comments.

> [!NOTE]
> This module might cause XHR to be rebinded and show all network requests as they're coming from your script.
> To understand the actual source of the network request, hover the mouse over the initiator to reveal the complete call stack for this request.

- `sdk.DataModel.MapComments.addMapComment(properties)`:

    **Deprecated! Use [sdk.DataModel.MapComments.addComment](https://www.waze.com/editor/sdk/classes/index.SDK.MapComments.html#addcomment) instead!**

    Adds a new map comment with the specified `properties`. Refer to the [official documentation for properties](https://web-assets.waze.com/wme_sdk_docs/production/latest/interfaces/index.SDK.MapComment.html) (only `geometry`, `subject`, `body`, and `lockRank` properties are allowed).
- `sdk.DataModel.MapComments.updateMapComment(properties)`:

    **Deprecated! Use [sdk.DataModel.MapComments.updateComment](https://www.waze.com/editor/sdk/classes/index.SDK.MapComments.html#updatecomment) instead!**

    Updates an existing map comment identified by `mapCommentId` with the new properties. The `mapCommentId` must be set in the `properties` argument, along with the new properties to apply.

# DataModel.PermanentHazards

Provides methods for managing permanent hazards, specifically school zones.

> [!NOTE]
> This module might cause XHR to be rebinded and show all network requests as they're coming from your script.
> To understand the actual source of the network request, hover the mouse over the initiator to reveal the complete call stack for this request.

- `sdk.DataModel.PermanentHazards.addSchoolZone(properties)`: Adds a new school zone with the specified properties.
  - Available `properties`:
    - `geometry` - Required. A GeoJSON Polygon representing the school zone.
    - `name` - An optional name of school.
    - `speedLimit` - An optional speed limit in school zone.
    - `excludedRoadTypes` - A list of [`RoadType` ids](https://web-assets.waze.com/wme_sdk_docs/production/latest/types/index.SDK.RoadType-1.html) to exclude from the school zone.

- `sdk.DataModel.PermanentHazards.updateSchoolZone(properties)`: Updates an existing school zone.
  - Available `properties` (except for the `schoolZoneId`, all other properties are optional):
    - `schoolZoneId` - Required. The school zone ID to update.
    - `geometry` - A GeoJSON Polygon representing the school zone.
    - `name` - An optional name of school.
    - `speedLimit` - An optional speed limit in school zone.
    - `excludedRoadTypes` - A list of [`RoadType` ids](https://web-assets.waze.com/wme_sdk_docs/production/latest/types/index.SDK.RoadType-1.html) to exclude from the school zone.

- `sdk.DataModel.PermanentHazards.getSchoolZoneById(args: { schoolZoneId: number })`: Retrieves a school zone by its ID. Note that this method takes an object with a `schoolZoneId` property, not the ID directly.

Example:
```js
const schoolZone = sdk.DataModel.PermanentHazards.getSchoolZoneById({ schoolZoneId: 12345 });
if (schoolZone) {
  // Do something with the school zone data. For example, update the school zone's name.
  sdk.DataModel.PermanentHazards.updateSchoolZone({ schoolZoneId: 12345, name: 'My School Zone' });
}
```

# Editing.CustomActions <sup>[SDK+ 1.4]</sup>
Provides methods for dispatching "Virtual Actions" that integrate natively into WME's undo/redo stack. This allows scripts to manage script-specific state changes (such as custom UI flags or virtual geometry manipulations) seamlessly alongside official WME map edits.

These custom actions are natively recognized by WME's linked-chain dependency tracker to prevent out-of-order undos, but they are flagged to bypass the save compiler, ensuring backend payloads never crash.

- `sdk.Editing.doCustomAction(properties)`<sup>[SDK+ 1.4]</sup>: Dispatches a custom action into the WME action manager stack
  - Available `properties`:
    - `description` (`string`): Required. Text describing the action, which will render directly in the WME change log panel.
    - `affectedObjects`: Required. An array of objects with an `objectType` which can be set to any [WME entity type](https://www.waze.com/editor/sdk/variables/index.SDK.ObjectType.html) and `objectId`, which is a `string` or `number`. Defines the map elements this action depends on to maintain WME's linked-chain integrity
    - `do` (`Function`): Required. A function containing the logic to execute the custom state change.
    - `undo` (`Function`): A function containing the logic to revert the custom state change. If not provided, the custom action will not support undo, and performing that action will immediately save the changes in the WME.
    - `redo` (`Function`): A function containing the logic to fast-track re-application. If omitted, the SDK defaults to invoking the `do` function.

# Editing.Transactions
Provides methods for managing transactional changes in the WME, allowing you to group multiple editing actions into a single, atomic operation.

Important methods:
- `sdk.Editing.doActions(cb: () => void, description?: string)`: A convenience method that handles the transaction lifecycle for you. It starts a transaction, executes the provided callback function `cb`, and then either commits the transaction (if `cb` completes successfully) or cancels it (if `cb` throws an error).

More methods:
- `sdk.Editing.beginTransaction()`: Starts a new transaction. All subsequent editing actions will be added to this transaction.
- `sdk.Editing.commitTransaction(description?: string)`: Commits the current transaction, applying all changes to the map. The optional `description` will be displayed in the WME's change log.
- `sdk.Editing.cancelTransaction()`: Cancels the current transaction, discarding all changes made since `beginTransaction()` was called.

Example:
```js
sdk.Editing.doActions(() => {
  // Perform multiple editing actions here...
  sdk.DataModel.Streets.addStreet(/* ... */);
  sdk.DataModel.Segments.addSegment(/* ... */);
  sdk.DataModel.Segments.updateAddress(/* ... */);
  sdk.DataModel.Venues.addVenue(/* ... */);
  sdk.DataModel.Venues.updateAddress(/* ... */);
}, "Create segment and venue");
```

# Events

> Available since v1.2.0

Enhances the SDK's events module with additional events you can subscribe to.

### Event: "wme-feature-editor-rendered"

> [!IMPORTANT]
> **Deprecated**. Please use the native `wme-feature-editor-open` event instead.

Triggered after the feature editor (left panel) has been rendered. Usually after selection changes.
It is similar to the "[wme-feature-editor-open](https://www.waze.com/editor/sdk/interfaces/index.SDK.SdkEvents.html#wme-feature-editor-opened)" event natively exists in the SDK, with the only difference being that it occurs on every single render and not just when it is first opened for that specific selection type.

This event allows editing the UI with a guarantee that it won't be overridden due to the feature editor unmount.

The payload for this event is the same as in the "[wme-feature-editor-open](https://www.waze.com/editor/sdk/interfaces/index.SDK.SdkEvents.html#wme-feature-editor-opened)" event.

### Event: "wme-sidebar-tab-opened"

> Available since v1.3.0

> [!IMPORTANT]
> **Deprecated**<sup>v1.4.0</sup>. Properties for this event deriving from SDK+ (`tabType` and `tabElement`) are deprecated in favor of Waze's official implementation, and these will be removed in a future version.

Triggered after a sidebar tab is rendered. It is useful to use with the optimized sidebar, as it'll notify your scripts when the sidebar tab becomes active and you can interact with it.

The payload for this event of this object type:
```ts
type SidebarTabOpenedPayload = {
  tabType: 'select' | 'solve' | 'events' | 'drives' | 'areas' | 'scripts' | 'settings';
  tabElement: HTMLElement;
}
```

# Middleware

The middleware system allows scripts to hook into specific WME processes or actions identified by `actionPoint` strings. Registered handlers can inspect, modify, or even prevent the default action from occurring. See the [Middleware System](Middleware-System) documentation for additional information.