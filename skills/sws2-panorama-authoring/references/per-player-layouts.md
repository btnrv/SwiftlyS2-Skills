# One layout per player

Give every player their own `custom_hud_layout` entity and block it from every other connection. Don't create one entity for the server and separate players only with the `...ForPlayer` setters, as the SwiftlyS2 guide's example does. Those setters write into per-slot lists inside the same entity, so everyone's state adds up in one place and can stop the server.

Contents: why · rules · `PlayerHud` · `PlayerHudLayouts` · use · limits · checks

## Why

- **An entity has a size limit.** The engine encodes all of an entity's values into a 98,304-byte buffer. When they don't fit, the server stops with `FATAL ERROR: PackEntity: g_pFlattenedSerializers->Encode false (ent N)`. The entity is encoded once for everyone, so values only one player sees count in full. The client has buffers of the same size, so raising the limit on the server doesn't help.
- **A layout never shrinks.** The setters update an entry or add one. `RemoveDialogVariableStringForPlayer` and `ResetForPlayer` keep the entries, `DoesNotHaveClass` is an entry too, and a leaving player's state stays. Deleting the entity is the only reset.
- **A layout lives for the whole map.** `custom_hud_layout` is on the list of classes a round restart preserves. A shared layout therefore collects every page anyone opened until the map changes.
- **Names are capped.** Panel ids, class names and variable names each have a table of 1,024 names per entity. After that, a setter for a new name does nothing.

These are engine internals, checked in the November 2026 CS2 builds. Check them again if behavior differs after a game update.

## Rules

- Create a player's layout the first time they need the UI, and keep it while they stay connected. Closing a window removes its `shown` class and releases capture. It doesn't despawn the entity.
- Block the entity index for every other connection before `DispatchSpawn`, using `GetAllPlayers()`. Bots, SourceTV and players without a pawn also receive entities.
- In `OnClientPutInServer`, block all existing layouts for the new connection. SwiftlyS2 drops a connection's blocks when it disconnects, and this event runs before the new client's first snapshot.
- Never unblock a layout, including before a despawn. SwiftlyS2 clears an index's blocks when the entity is deleted. Blocks are shared by all plugins, so an unblock can also undo another plugin's. Unblocking a live entity could crash clients with `CopyExistingEntity: missing client entity N` before SwiftlyS2 1.6.0.
- Key layouts by slot and `SessionId`, so a new connection in the slot never gets the previous player's layout.
- Despawn on disconnect and on unload. Forget all layouts on map unload. Don't rebuild them on round restart.
- Send every write through one wrapper that skips unchanged values and refuses writes past the limits. Write a value that all viewers share to each viewer's layout, and don't use the global setters.
- Accept a click only when the clicked layout belongs to `PlayerId`. The client names the layout.

The layout XML and CSS stay the same, so moving a plugin from a shared entity to this needs no addon update.

## `PlayerHud`

The wrapper for one player's entity. Its cache is exact because a new entity always gets a new `PlayerHud`.

```csharp
using System.Text;
using SwiftlyS2.Shared.Natives;
using SwiftlyS2.Shared.SchemaDefinitions;

// One player's layout and what it already shows. Game thread only.
internal sealed class PlayerHud(int slot, ulong sessionId, CCSCustomHudLayout entity, CHandle<CCSCustomHudLayout> handle, string layoutPath)
{
    public const int MaxNames = 1024;       // per name table: panel ids, class names, variable names
    public const int MaxValueBytes = 98_304; // the engine's buffer for one entity

    private readonly Dictionary<(string Panel, string Variable), string> _texts = [];
    private readonly Dictionary<(string Panel, string Class), bool> _classes = [];
    private readonly HashSet<string> _panels = [];
    private readonly HashSet<string> _classNames = [];
    private readonly HashSet<string> _variables = [];
    private CCSCustomHudLayout? _entity = entity;
    private int _bytes = 1024 + Size(layoutPath); // the entity's own fields

    public int Slot => slot;
    public ulong SessionId => sessionId;
    public CHandle<CCSCustomHudLayout> Handle => handle;
    public CCSCustomHudLayout? Entity => _entity;
    public bool CaptureEnabled { get; private set; }
    public int ClassNameCount => _classNames.Count;

    // A write was refused. Remove the layout and redraw on a fresh one.
    public bool IsFull { get; private set; }

    public void Text(string panel, string variable, string value)
    {
        if (_entity is null)
            return;

        var key = (panel, variable);
        var known = _texts.TryGetValue(key, out var current);
        if (known && current == value)
            return;

        var growth = known ? Size(value) - Size(current!) : 5 + Size(value);
        if (!TryReserve(panel, _variables, variable, growth))
            return;

        _texts[key] = value;
        _entity.SetDialogVariableStringForPlayer(slot, panel, variable, value);
    }

    public void Class(string panel, string name, bool present)
    {
        if (_entity is null)
            return;

        var key = (panel, name);
        var known = _classes.TryGetValue(key, out var current);
        if (known && current == present)
            return;

        if (!TryReserve(panel, _classNames, name, known ? 0 : 5))
            return;

        _classes[key] = present;
        _entity.SetHasClassForPlayer(slot, panel, name, present
            ? EHudPanelClassStatus_t.k_eHudPanelClassStatus_HasClass
            : EHudPanelClassStatus_t.k_eHudPanelClassStatus_DoesNotHaveClass);
    }

    public void SetCapture(bool enabled)
    {
        if (_entity is null || CaptureEnabled == enabled)
            return;

        CaptureEnabled = enabled;
        _entity.SetInputCaptureEnabledForPlayer(slot, enabled);
    }

    public void Detach()
    {
        _entity = null;
        CaptureEnabled = false;
    }

    // An entry costs at most 5 bytes (two indexes and a status or flag) plus its string and any new names.
    private bool TryReserve(string panel, HashSet<string> names, string name, int growth)
    {
        var newPanel = !_panels.Contains(panel);
        var newName = !names.Contains(name);
        growth += (newPanel ? Size(panel) : 0) + (newName ? Size(name) : 0);
        if ((newPanel && _panels.Count >= MaxNames) || (newName && names.Count >= MaxNames)
            || (growth > 0 && _bytes + growth > MaxValueBytes))
        {
            IsFull = true;
            return false;
        }

        _panels.Add(panel);
        names.Add(name);
        _bytes += growth;
        return true;
    }

    private static int Size(string value) => Encoding.UTF8.GetByteCount(value) + 1;
}
```

## `PlayerHudLayouts`

Creates, hides and removes the entities.

```csharp
using SwiftlyS2.Shared;
using SwiftlyS2.Shared.Events;
using SwiftlyS2.Shared.Natives;
using SwiftlyS2.Shared.Players;
using SwiftlyS2.Shared.SchemaDefinitions;

// One custom_hud_layout per player, sent to that player only. Game thread only.
internal sealed class PlayerHudLayouts(ISwiftlyCore core, string layoutPath)
{
    private readonly Dictionary<int, PlayerHud> _bySlot = [];
    private readonly Dictionary<uint, PlayerHud> _byEntity = [];

    // Something else deleted a live layout. Raised inside the deletion: redraw on a later world update.
    public event Action<PlayerHud>? Lost;

    public void Start()
    {
        core.Event.OnClientPutInServer += OnClientPutInServer;
        core.Event.OnClientDisconnected += OnClientDisconnected;
        core.Event.OnEntityDeleted += OnEntityDeleted;
        core.Event.OnMapUnload += OnMapUnload;
    }

    public void Stop()
    {
        core.Event.OnClientPutInServer -= OnClientPutInServer;
        core.Event.OnClientDisconnected -= OnClientDisconnected;
        core.Event.OnEntityDeleted -= OnEntityDeleted;
        core.Event.OnMapUnload -= OnMapUnload;
        foreach (var hud in _bySlot.Values.ToArray())
            Despawn(hud);
    }

    public PlayerHud? Get(IPlayer player) =>
        _bySlot.TryGetValue(player.PlayerID, out var hud) && hud.SessionId == player.SessionId ? hud : null;

    public PlayerHud Ensure(IPlayer player)
    {
        if (Get(player) is { } existing)
            return existing;

        Remove(player.PlayerID); // left over from the slot's previous connection

        var entity = core.EntitySystem.CreateEntity<CCSCustomHudLayout>();
        var handle = core.EntitySystem.GetRefEHandle(entity);
        entity.StrLayout = layoutPath;
        entity.StrLayoutUpdated();
        entity.Observable = false; // spectators keep seeing their own state, not the observed player's
        entity.ObservableUpdated();

        // Block before spawning. GetAllPlayers covers bots, SourceTV and players without a pawn; they receive entities too.
        foreach (var viewer in core.PlayerManager.GetAllPlayers())
        {
            if (viewer.PlayerID != player.PlayerID)
                viewer.ShouldBlockTransmitEntity((int)handle.EntityIndex, true);
        }

        var hud = new PlayerHud(player.PlayerID, player.SessionId, entity, handle, layoutPath);
        _bySlot[hud.Slot] = hud;
        _byEntity[handle.Raw] = hud;
        entity.DispatchSpawn();
        return hud;
    }

    public void Remove(int slot)
    {
        if (_bySlot.TryGetValue(slot, out var hud))
            Despawn(hud);
    }

    // The clicked layout, only when it belongs to the player who clicked.
    public PlayerHud? FromClick(IOnCustomHudClickedEvent e) =>
        _byEntity.TryGetValue(core.EntitySystem.GetRefEHandle(e.CustomHudLayout).Raw, out var hud) && hud.Slot == e.PlayerId
            ? hud : null;

    // Leaves the transmit blocks in place: SwiftlyS2 clears them when the entity is really gone.
    private void Despawn(PlayerHud hud)
    {
        var entity = hud.Entity;
        Forget(hud);
        entity?.Despawn();
    }

    private void Forget(PlayerHud hud)
    {
        hud.Detach();
        _byEntity.Remove(hud.Handle.Raw);
        _bySlot.Remove(hud.Slot);
    }

    // A new connection starts with no blocks. This runs before its first snapshot.
    private void OnClientPutInServer(IOnClientPutInServerEvent e)
    {
        if (core.PlayerManager.GetPlayer(e.PlayerId) is not { } player)
            return;

        foreach (var hud in _bySlot.Values)
        {
            if (hud.Slot != player.PlayerID)
                player.ShouldBlockTransmitEntity((int)hud.Handle.EntityIndex, true);
        }
    }

    private void OnClientDisconnected(IOnClientDisconnectedEvent e) => Remove(e.PlayerId);

    private void OnEntityDeleted(IOnEntityDeletedEvent e)
    {
        if (e.Entity.Entity is { } identity && _byEntity.TryGetValue(identity.EntityHandle.Raw, out var hud))
        {
            Forget(hud);
            Lost?.Invoke(hud);
        }
    }

    // The engine deletes the entities with the map.
    private void OnMapUnload(IOnMapUnloadEvent e)
    {
        foreach (var hud in _bySlot.Values.ToArray())
            Forget(hud);
    }
}
```

## Use

Create one `PlayerHudLayouts` per layout file with the compiled path, such as `panorama/layout/custom_game/sample/menu.vxml_c`. Call `Start()` before the first `Ensure`, and `Stop()` on unload. Both need the game thread, and a reload can call `Load` and `Unload` from another thread. Subscribe the click handler to `Core.Event.OnCustomHudClicked`.

```csharp
private void OpenMenu(IPlayer player)
{
    var hud = _huds.Ensure(player);
    hud.Text("Title", "title", "Settings");
    hud.Class("MenuRoot", "shown", true);
    hud.SetCapture(true);
}

private void CloseMenu(IPlayer player)
{
    if (_huds.Get(player) is not { } hud)
        return;

    hud.Class("MenuRoot", "shown", false);
    hud.SetCapture(false);
}

private void OnCustomHudClicked(IOnCustomHudClickedEvent e)
{
    if (_huds.FromClick(e) is not { CaptureEnabled: true } hud
        || Core.PlayerManager.GetPlayer(e.PlayerId) is not { } player || player.SessionId != hud.SessionId)
        return;

    if (e.ButtonId == "close")
        CloseMenu(player);
}
```

If `Lost` fires while the player still has the UI open, queue `Core.Scheduler.NextWorldUpdate`, check the player's `SessionId`, then call `Ensure` and redraw everything.

Several plugins can use this side by side, each with its own copy and its own entities. Any layout that captures a player's input frees the cursor, so have one UI release capture before another opens.

## Limits

A UI whose panel ids, classes and variables come from a fixed set stays well below both limits. Names made from data don't, such as one artwork class per item. For those, check `ClassNameCount` before a render. When the render could pass a cap you set below `MaxNames`, call `Remove(slot)`, `Ensure(player)` and redraw everything. The player sees one short reload. The byte limit can come first: each artwork class costs its name once, plus up to 5 bytes for every panel that shows it.

`IsFull` means a write was refused, so the UI is missing something. Treat it as a bug in the cap.

## Checks

Test with two players on a client that has the addon mounted:

1. Both open the UI. Each sees only their own content, and clicks act on the right player.
2. A third player joins while it is open and sees nothing.
3. The UI still works after a round restart, a reconnect and a map change.
4. After closing, the cursor is released and reopening shows current values.
