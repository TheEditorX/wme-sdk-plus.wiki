WME SDK Plus is organized into modular patches, each providing a set of related features.

# DataModel.BigJunctions
Provides methods for managing junction boxes.
- `sdk.DataModel.BigJunctions.addBigJunction(properties)`: Adds a new junction box. Returns the ID of the newly created Junction Box.
  - Available `properties`:
    - `geometry` - Required. A GeoJSON Polygon representing the Junction Box. Nodes within that geometry will be added to the Junction Box.

# DataModel.MapComments
Provides methods for working with map comments.
- `sdk.DataModel.MapComments.addMapComment(properties)`: Adds a new map comment with the specified `properties`. Refer to the [official documentation for properties](https://web-assets.waze.com/wme_sdk_docs/production/latest/interfaces/index.SDK.MapComment.html) (only `geometry`, `subject`, `body`, and `lockRank` properties are allowed).
- `sdk.DataModel.MapComments.updateMapComment(properties)`: Updates an existing map comment identified by `mapCommentId` with the new properties. The `mapCommentId` must be set in the `properties` argument, along with the new properties to apply.

# DataModel.PermanentHazards
Provides methods for managing permanent hazards, specifically school zones.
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

# Editing.Transactions
Provides methods for managing transactional changes in the WME, allowing you to group multiple editing actions into a single, atomic operation.

Defined methods:
- `sdk.Editing.beginTransaction()`: Starts a new transaction. All subsequent editing actions will be added to this transaction.
- `sdk.Editing.commitTransaction(description?: string)`: Commits the current transaction, applying all changes to the map. The optional `description` will be displayed in the WME's change log.
- `sdk.Editing.cancelTransaction()`: Cancels the current transaction, discarding all changes made since `beginTransaction()` was called.
- `sdk.Editing.doActions(cb: () => void, description?: string)`: A convenience method that handles the transaction lifecycle for you. It starts a transaction, executes the provided callback function `cb`, and then either commits the transaction (if `cb` completes successfully) or cancels it (if `cb` throws an error).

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

# Middleware

The middleware system allows scripts to hook into specific WME processes or actions identified by `actionPoint` strings. Registered handlers can inspect, modify, or even prevent the default action from occurring.

* **`sdk.Events.registerMiddleware(actionPoint, handler)`**: Registers a middleware handler function for a specific action point.
    * `actionPoint`: A `string` identifying the action to intercept (e.g., `'closures.save'`, `'segment.update'`). Action points use dot notation. *(See [List of Action Points](Action-Points) for available points and their data structures)*.
    * `handler`: A function (`(context, next) => Promise<void> | void`) that will be executed when the `actionPoint` is triggered. It receives two arguments:
        * `context`: An object containing information about the action:
            * `context.actionPoint`: The `string` name of the action point being processed.
            * `context.originalData`: An **immutable** deep snapshot of the data associated with the action *before* any middleware ran. Useful for comparison.
            * `context.data`: A **mutable** deep copy of the data. Middleware handlers should modify this object directly to influence the outcome of the action. Changes persist for subsequent handlers and the final processing step.
        * `next`: A function to call to pass control to the next middleware handler in the chain, or to the final WME/SDK+ processing logic if it's the last handler.
            * Call `next()` for synchronous continuation or `await next()` to wait for the rest of the chain to complete asynchronously.
            * The `next()` function returns a `Promise` that resolves or rejects based on the outcome of the downstream chain or final action.
    * **Returns**: An `UnregisterFunction` (a zero-argument function). Calling this function will remove this specific middleware handler instance.

* **Action Prevention**: A middleware handler can prevent the default action and stop subsequent handlers by throwing an error. It's recommended to throw `WmeSDK.Errors.MiddlewarePreventedError` for intentional prevention (e.g., due to validation failure).

* **Handler Execution**: Handlers for a given `actionPoint` are executed in the order they were registered.

**Example:** Adding a signature to all sent comments in any update request

```javascript
const unregister = wmeSdk.Events.registerMiddleware(
  'updateRequests.addComment',
  (context, next) => {
    const username = wmeSdk.state.getUserInfo()?.userName ?? 'Waze Map Editor';
    context.data.message += '\n\nKind regards,\n
  },
);
```