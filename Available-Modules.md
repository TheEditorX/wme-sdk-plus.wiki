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

# Middleware

The middleware system allows scripts to hook into specific WME processes or actions identified by `actionPoint` strings. Registered handlers can inspect, modify, or even prevent the default action from occurring. See the [Middleware System](Middleware-System) documentation for additional information.