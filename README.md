# Roblox Dev - Baseplate Foundation

## Workflow: **Partially Managed** (Research-Backed)

Based on [Rojo + Git workflows](https://create.roblox.com/docs/projects/file-based-workflows), this setup uses Git as a **secondary version control layer** for milestone snapshots and rollback, while Roblox Studio remains your primary workspace.

### Source of Truth:
- **Git:** Your history, checkpoints, and code structure
- **Roblox Studio:** Your visual hierarchy, terrain, and content

---

## Current State (Clone Game - PlaceID: 117694236115598)

**Captured:** December 25, 2026  
**Studio Mode:** Edit  
**Total Descendants:** ~6 instances

---

## The "As We Go" Branch Strategy

Each branch captures a **milestone moment** in your journey:

| Branch | Purpose | When to Use |
|--------|---------|-------------|
| **`main`** | Your evolving workspace | Daily editing, current work-in-progress |
| **`v1.0`** | The foundation snapshot | "Where did I start?" reference point |
| **`v1.1`** | First major feature | After adding your first big system |
| **`v1.2`** | Second evolution | After a significant map expansion |

---

## Workspace Structure

Your baseplate foundation consists of:

### Core Components
- **Terrain** - The ground layer
- **Baseplate (Part)** - Your main platform at 0, 10, 0
- **SpawnLocation** - Where players spawn (with decal and texture)
- **Camera** - Your viewpoint camera

### Storage Services (Ready for Content)

#### ServerScriptService
*Currently empty/minimal*  
→ Use this for server-side logic, events, and state management

#### ReplicatedStorage
*Empty, ready for tools*  
→ Perfect for shared assets, tools, and networked objects

#### StarterPack
*Has default GUI elements*  
→ Contains buttons, frames, and UI components from the baseplate template

---

## The "As We Go" Workflow

### **1. Live on `main`**
Your evolving workspace where you do your daily editing.

### **2. Modify in Studio**
Add parts, models, scripts, terrain edits, lighting effects.

### **3. Tell Me the Milestone**
When you hit a milestone (e.g., "added all the platforms"), say:
- **"git commit"** → I'll create `v1.1` at this new state
- **"foundation complete"** → I'll snapshot your baseplate foundation
- **"mechanics ready"** → I'll capture your first gameplay system

### **4. Rollback Anytime**
```bash
git checkout v1.0
# Now you're back to where you started!
```

---

## Tools Loaded

- **Scene Analysis** - For performance tracking and instance counting
- **Search Game Tree** - For exploring your hierarchy
- **Inspect Instance** - For detailed property viewing

---

## Your First Milestone: The Foundation

You currently have a clean baseplate with:
- ✅ Terrain foundation
- ✅ Baseplate platform
- ✅ Spawn location marker
- ✅ Camera viewpoint

**Next milestone:** Add your first gameplay mechanic or zone, then commit! 🎯