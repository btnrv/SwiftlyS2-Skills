# SwiftlyS2 custom HUD integration

Use `SwiftlyS2.Shared.SchemaDefinitions.CCSCustomHudLayout` and confirm APIs against the installed SwiftlyS2 release's stable or beta documentation.

## Spawn and show

Create one layout entity per player and send it only to that player. The `PlayerHudLayouts` and `PlayerHud` classes in [one layout per player](per-player-layouts.md) do this, including transmit blocking, unchanged-value checks and the engine's size limits. Don't copy the single shared entity from the SwiftlyS2 guide's example: it grows with every player and page until the server stops.

```csharp
var hud = _huds.Ensure(player); // creates the player's own layout the first time
hud.Text("Title", "title", "Settings");
hud.Class("MenuRoot", "shown", true);
hud.SetCapture(true);
```

These calls wrap `SetDialogVariableStringForPlayer`, `SetHasClassForPlayer` and `SetInputCaptureEnabledForPlayer` with the owner's `PlayerID`.

Set `StrLayout` to the exact compiled resource, such as `panorama/layout/custom_game/sample/menu.vxml_c`, then call `StrLayoutUpdated()` before `DispatchSpawn()`. SwiftlyS2's example uses the source `.xml` name, but with that path a client can show an empty layout even when the compiled file is installed.

Per-player dialog strings use `(playerId, panelId, variableName, value)`. A Label with `id="Title" text="{s:title}"` uses panel `Title` and variable `title`. The global variant omits `playerId`. Per-player getters return `null` for an unset override; removing the override restores the global displayed value but doesn't free the entry. With one layout per player, use only the per-player setters.

Class state uses `EHudPanelClassStatus_t`: `k_eHudPanelClassStatus_HasClass`, `k_eHudPanelClassStatus_DoesNotHaveClass`, or `k_eHudPanelClassStatus_Undefined`. Pass the enum to SwiftlyS2 methods, matching the target signature. The boolean examples in other frameworks do not define this API.

Synchronous mutation methods are thread-unsafe, and so are the `PlayerHud` classes. With those, schedule the whole update onto the game thread. For direct calls from background/async work, use documented counterparts such as `SetDialogVariableStringForPlayerAsync`, `SetHasClassForPlayerAsync`, and `SetInputCaptureEnabledForPlayerAsync`, or schedule onto the game thread. Getters remain synchronous.

## Receive clicks

Subscribe to `Core.Event.OnCustomHudClicked` during load and unsubscribe during unload. `IOnCustomHudClickedEvent` exposes `PlayerId`, `ButtonId`, and `CustomHudLayout`.

Identify the owned layout by entity handle and check that its owner is `PlayerId` before resolving the Button ID to an action. The client reports which layout was clicked. Confirm the player's active interaction and current eligibility server-side. Use existing action/validation logic for both mouse and keyboard routes. Click notifications are shared across layouts.

Input capture enables the cursor and Button clicks. Show the player's layout before capturing. On close, remove that player's `shown` class with `k_eHudPanelClassStatus_DoesNotHaveClass` and call `SetInputCaptureEnabledForPlayer(playerId, false)`. Release capture when replacing the interaction as well.

Layout construction resets input capture. Enable it after spawning the layout and reapply it for an active interaction after a layout rebuild, including a `StrLayout` change.

## Lifecycle and manager integration

Track the HUD entity and subscriptions as plugin-owned resources. Create a player's layout when they first need it, despawn it on disconnect and unload, and forget all of them on map unload, because the engine deletes them with the map. A round restart keeps layouts, so don't rebuild them then. Disable capture on close.

To show a menu on the HUD, register an `IMenuRenderer` with `Core.Menu` (beta), as described in [menu renderers](../../sws2-menus/references/renderers.md#panorama-hud-renderer). The menu system owns opening, closing, focus and key input. The renderer pushes Panorama state and the click handler routes buttons to the session. For classic `Core.MenusAPI`, use the `IMenuAPI` adapter in [legacy custom rendering](../../sws2-menus/references/legacy/custom-rendering.md). In both cases, support only the controls you implement and verify the whole route in game.

Reference: [SwiftlyS2 custom HUD guide](https://swiftlys2.net/docs/development/custom-hud).
