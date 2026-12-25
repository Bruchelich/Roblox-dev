# Roblox Dev - Baseplate Foundation

## Workflow Type: **Partially Managed** (Research-Backed)

Based on [Rojo + Git workflows](https://create.roblox.com/docs/projects/file-based-workflows), this setup uses Git as a **secondary version control layer** for snapshots and rollback, while Roblox Studio remains your primary workspace.

### Source of Truth:
- **Git:** Your history, checkpoints, and code structure
- **Roblox Studio:** Your visual hierarchy, terrain, and content

---

## Current State (Clone Game - PlaceID: 117694236115598)

**Captured:** December 25, 2026  
**Studio Mode:** Edit  
**Total Descendants:** ~6 instances

---

## Workspace Structure

Your baseplate foundation consists of:

### Core Components
- **Terrain** - The ground layer
- **Baseplate (Part)** - Your main platform at 0, 10, 0
- **SpawnLocation** - Where players spawn
- **Camera** - Your viewpoint camera

### Spawn Location Details
The SpawnLocation contains:
- **Decal** - Visual marker at spawn point
- **Texture** - Surface detail on the baseplate

---

## Storage Services (Ready for Content)

### ServerScriptService
*Currently empty/minimal*  
→ Use this for server-side logic, events, and state management

### ReplicatedStorage  
*Currently empty*  
→ Perfect for shared assets, tools, and networked objects

### StarterPack
*Has default GUI elements*  
→ Contains buttons, frames, and UI components from the baseplate template

---

## Git History Strategy

You now have **3 version branches** pointing to this snapshot:

| Branch | Purpose |
|--------|---------|
| `main` | Your evolving workspace (current work) |
| `v1.0` | First checkpoint of your foundation |
| `v1.1` | Second checkpoint |
| `v1.2` | Third checkpoint |

---

## Next Steps

1. **Modify the map** in Roblox Studio (add zones, mechanics, etc.)
2. **Tell me "git commit"** → I'll create a new version branch at that commit
3. **Rollback anytime** → Checkout `v1.0` to see where you started

---

## Tools Loaded

- **Scene Analysis** - For performance tracking and instance counting
- **Search Game Tree** - For exploring your hierarchy
- **Inspect Instance** - For detailed property viewing