# XR Museum Experience — Figmin API Feasibility & Architecture Plan

## Context

The goal is to build an XR museum experience in Figmin where visitors can explore installations that react to their presence. The key interaction is gaze-triggered: when a user looks at an installation, new content (labels, 3D models, effects) spawns into the space. This plan assesses whether the Figmin API supports this and lays out how to implement it.

---

## Feasibility Assessment

**Verdict: Yes — with one manual workaround.**

The Figmin API is well-suited for this use case. The only gap is that there are **no native gaze/look-at events** — these must be implemented manually via a per-frame raycast from the camera. Everything else (spawning content, spatial audio, hand interaction, effects) is natively supported.

### What the API supports natively

| Interaction | API Surface |
|---|---|
| Head/gaze direction | `figmin.getCamera().transform.position` + `.forward` in `setUpdateFunction()` |
| Hand tracking presence | `bodypart.onTrackingChanged()` |
| Hand grab | `bodypart.onGrabChanged()` |
| Proximity triggers | `collider.onTriggerEnter/Exit()` |
| Raycasting | `figmin.raycast({ origin, direction, maxDistance, lookupObject })` |
| Spawn 3D text | `figmin.createObject(ObjectType.TEXT3D, { text, position, ... })` |
| Spawn 3D models | `figmin.createObject(ObjectType.MODEL3D, { url, position, ... })` |
| Spawn images | `figmin.createObject(ObjectType.IMAGE, { url, position, ... })` |
| Spawn lights | `figmin.createObject(ObjectType.LIGHT, { lightType, color, ... })` |
| Spatial audio | `figmin.createObject(ObjectType.AUDIO, { url, position, ... })` |
| Procedural geometry | `figmin.createObject(ObjectType.SKETCH, { brushStrokes: [...] })` |
| Animation/motion | `obj.motion.setPositionAnimation()`, `.setRotationAnimation()` |
| Multiplayer authority | `figmin.isMasterClient()` guard on all spawning |

### Gaze-triggered spawning — manual implementation

```javascript
// In your app's onStart, after installation objects are ready:
figmin.setUpdateFunction((dt) => {
    figmin.raycast({
        origin: figmin.getCamera().transform.position,
        direction: figmin.getCamera().transform.forward,
        maxDistance: 8,
        lookupObject: true
    }, (hit) => {
        installations.forEach(inst => {
            const isGazedAtNow = hit?.object === inst.anchor;
            if (isGazedAtNow && !inst.isGazedAt) {
                spawnInfoContent(inst);
            }
            inst.isGazedAt = isGazedAtNow;
        });
    });
});
```

**Note on camera vs. HEAD bodypart**: This uses `figmin.getCamera()` rather than `figmin.getPlayerBodypart(player, BodypartType.HEAD)` for gaze direction. `getCamera()` is synchronous and is the documented render viewpoint of the local player; the HEAD bodypart requires async setup (`onStart`, then checking `.bodypart.tracked`) and its `rayForward` field is only demonstrated in the API docs for hand-pointing interactions, not gaze. `getCamera()` is the more direct, lower-overhead source for "what is the player looking at."

**Design decisions for this function**:
- Gaze state (`isGazedAt`) is stored directly on each installation object rather than in a separate id-keyed dictionary, so there's one source of truth per installation.
- `hit?.object` uses optional chaining so a miss (`hit === null`) safely resolves to "not gazing" instead of throwing.
- The edge-trigger (`isGazedAtNow && !inst.isGazedAt`) fires `spawnInfoContent` once on gaze-enter, not every frame while gaze is held.
- `getCamera()` is called twice (once for `origin`, once for `direction`) — a deliberate readability-over-micro-optimization choice for now; revisit if profiling shows it matters.

---

## Architecture

### Scene structure per installation

Each museum installation is an **anchor object** (MODEL3D or SKETCH) that acts as the raycast target. When gazed at, a cluster of child objects spawns around it:

```
Installation Anchor (MODEL3D)
├── Title label (TEXT3D) — spawned on gaze
├── Description card (TEXT3D or APP) — spawned on gaze
├── Highlight light (LIGHT) — spawned on gaze
├── Ambient audio (AUDIO) — spawned on gaze
└── Detail models (MODEL3D[]) — spawned on gaze
```

### Interaction tiers

1. **Gaze** — passive, just look at it → info spawns (implemented via raycast loop)
2. **Proximity** — walk close → trigger ambient audio/glow (`collider.onTriggerEnter`)
3. **Grab** — reach out and grab → pull up a floating detail view (`bodypart.onGrabChanged`)
4. **Pinch/trigger** — controller trigger → cycle through info panels (`enableInputConnect()`)

### Key implementation rules to follow

- All spawned objects must wait for `onStart()` before setting properties (they're UNINITIALIZED on return from `createObject`)
- SKETCH objects must receive `brushStrokes` at creation time — cannot be set later
- All object spawning must be gated on `figmin.isMasterClient()` for multiplayer correctness
- Vector/position assignments must use full new objects: `obj.transform.position = { x, y, z }` — mutation won't propagate
- Call `enableInputConnect()` at startup if using controller triggers for cycling panels

### Content to spawn on gaze (per installation)

- **TEXT3D**: title + description (museum placard equivalent)
- **LIGHT**: point light above the installation to highlight it
- **AUDIO**: ambient thematic audio loop
- **MODEL3D** or **IMAGE**: supplementary artifact (reference photo, 3D scan)
- **TRAIL**: subtle particle effect to draw attention

---

## Implementation Steps

1. **Scaffold the app** — write `FigminPreload` + `FigminReady` entry points; call `enableInputConnect()` at start
2. **Define installation data** — array of `{ id, url, position, title, description, audioUrl }` objects
3. **Spawn anchors** — `createObject(MODEL3D, ...)` for each installation at scene load, collect refs in `installations[]`
4. **Gaze loop** — `setUpdateFunction()` with camera raycast; on gaze-enter per installation, call `spawnInfoContent(inst)`
5. **spawnInfoContent()** — creates TEXT3D label, LIGHT, AUDIO, optional MODEL3D detail; waits for `onStart()` on each
6. **Proximity triggers** — add colliders to anchor objects; use `onTriggerEnter` to fade in ambient audio before gaze
7. **Hand grab** — attach `onGrabChanged` to hand bodyparts; on grab of an installation, spawn a floating detail panel
8. **Cleanup** — on gaze-exit (optional), animate spawned objects away using `motion.setPositionAnimation()` + destroy after delay
9. **Multiplayer guard** — wrap all `createObject` calls in `if (figmin.isMasterClient())`

---

## Critique: Potential Pitfalls

### 1. Raycasting at 90Hz — Quest 3 Performance Risk (HIGH)

**The problem**: `setUpdateFunction` fires at the display refresh rate (90Hz on Quest 3). A `figmin.raycast()` call per frame means ~90 raycast operations per second, each crossing the JS-to-engine bridge with a callback. On Snapdragon XR2 Gen 2 (Quest 3's chip), sustained scripting overhead at 90Hz is a real concern — especially since Figmin runs JavaScript on top of the engine, adding serialization cost to every call.

**Mitigation — throttle to ~7Hz**:
```javascript
let timeSinceRaycast = 0;
const RAYCAST_INTERVAL_MS = 150; // 6-7 casts/sec is plenty for gaze UX

figmin.setUpdateFunction((dt) => {
    timeSinceRaycast += dt * 1000;
    if (timeSinceRaycast < RAYCAST_INTERVAL_MS) return;
    timeSinceRaycast = 0;
    // ... do the raycast
});
```
This is a ~12x reduction in bridge crossings with no perceptible UX difference for gaze detection.

**Mitigation — dwell timer**: Rather than triggering on first gaze frame, require the user to hold gaze for 500–800ms. This naturally tolerates throttling and prevents accidental triggers as users scan the room:
```javascript
let gazeDwell = {}; // installationId → accumulated ms

// inside throttled raycast callback:
if (hit?.object === inst.anchor) {
    gazeDwell[inst.id] = (gazeDwell[inst.id] || 0) + timeSinceRaycast;
    if (gazeDwell[inst.id] > 700 && !spawned.has(inst.id)) {
        spawnInfoContent(inst);
        spawned.add(inst.id);
    }
} else {
    gazeDwell[inst.id] = 0;
}
```

**Mitigation — proximity pre-filter**: Use `collider.onTriggerEnter` on a large sphere around each installation to gate the raycast. Only run the gaze loop when the player is within range of at least one installation, halting it entirely in empty gallery corridors.

---

### 2. Object Accumulation / Memory Leak (HIGH)

Spawning info content on gaze but never destroying it means the scene fills with orphaned TEXT3D, AUDIO, and LIGHT objects as users walk the museum. Quest 3 has 8GB RAM shared with the OS and rendering pipeline — unbounded object counts will eventually cause frame drops or crashes.

**Required**: Track all spawned objects per installation in a managed array and call `obj.destroy()` when the user moves to another installation (or after a time limit). Cap the total number of live spawned objects.

---

### 3. Race Condition with Async `onStart` (MEDIUM)

`createObject()` returns an UNINITIALIZED object. If a user gazes at installation A, triggers a spawn, then looks away before `onStart` fires — the content still spawns but its state is stale. In a dwell-timer scheme this window is small, but in a fast scan it's real.

**Mitigation**: Track "pending spawns" as a separate flag distinct from "spawned." Cancel or no-op the `onStart` callback if gaze has already left.

---

### 4. Multiplayer Spawn Authority Gap (MEDIUM)

Only the master client can spawn objects. Non-master visitors who look at installations first will see nothing happen from their side. The master client drives all spawning, so its own gaze loop is the trigger — other users' gaze is invisible to it.

**Options**:
- Use `figmin.sendMessage()` for non-master clients to notify the master that a user is gazing at installation X (small message, well within the size limit)
- Accept the limitation: master client's gaze is the museum curator, others just observe

---

### 5. Spatial Audio Memory Pressure (MEDIUM)

Loading a separate AUDIO object per installation (each streaming a file) multiplies memory usage. Six installations with ambient audio = six audio buffers held in memory simultaneously.

**Mitigation**: Use a single shared AUDIO object per installation that is created on first trigger and recycled (reposition rather than destroy/recreate) if the user re-engages.

---

### 6. Dead-Center Raycast Only Catches Exact Gaze (LOW)

`camera.transform.forward` is a single ray — it only hits objects the user looks at perfectly dead-center. Users glancing near an installation (peripheral view) won't trigger it. For a museum this is actually intentional (deliberate attention), but walls, pillars, and occlusion could frustrate users who think they're looking at something.

**Mitigation**: Use a sphere collider trigger as a secondary activation fallback, or expand the raycast to a small cone (3 rays at slightly offset angles) at the cost of more bridge calls.

---

### 7. Lost References Without Scene Graph (LOW)

Figmin has no `listAllObjects()`. If the app reinitializes or a network reconnect occurs, all spawned object refs are gone with no way to recover them. Orphaned objects persist in the scene but can't be destroyed.

**Mitigation**: Destroy all managed objects in an `onDestroy` on the root anchor, and keep a flat `spawnedObjects[]` array for cleanup.

---

## Verification

- Load the app in Figmin on a Meta Quest or simulator
- Walk up to an installation and look directly at it — verify info content appears
- Look away — verify content fades/clears (if despawn is implemented)
- Use hand tracking: grab an anchor and verify detail panel spawns
- Test in multiplayer: join as non-master and verify no duplicate spawning
- Confirm spatial audio plays from the installation's position
