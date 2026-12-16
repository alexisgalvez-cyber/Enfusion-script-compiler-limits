# Enfusion script compiler limits — field guide for modders and their AI assistants

**Version 0.1 — 2026-12-16 — Arma Reforger 1.9.0.42** · Research by the Task Force Neptune (TFN) modding team, building on the Ravens / Muninn project. Work in progress: sections marked ❓ are open; results may change with game updates.

**How to use this file.** Read it yourself, or paste the whole file into your AI coding assistant's context before asking it to write or refactor Enforce Script. Section 10 is written as direct instructions for the assistant. Every number below was measured on a local dedicated server and on the game client unless marked otherwise.

Legend: ✅ measured and reproduced · ⚠ measured once / partial · ❓ open question.

---

## 1. TL;DR

- Enfusion compiles the scripts of the game **and of every loaded mod** together, per **script module** (`Core`, `GameLib`, `Game`). Each module has **two hidden budgets**. A big modset can exhaust the `Game` module's budgets; one mod update can then stop a server that worked the day before.
- **Limit 1** (the common one): the server *compiles*, then crashes at startup with `Virtual Machine Exception` / `NULL pointer to instance` in `#InitGlobals`. Vanilla leaves **4,556 probe units** in `Game`.
- **Limit 2**: compilation fails with `Too many instructions per function` on vanilla files, then `Can't compile "Game" script module!`.
- **Server and every client compile the same thing and hit the same limits**, to the unit (✅).
- Limit 1 is **not** "number of functions" and **not** "number of classes". It is mostly: **new generic types** (1 unit each) + **calls to the mod's own instance methods** (≈ 0.07 unit per calling class) + **container operations on locals/parameters** (≈ 0.07 each). Declarations, members, attributes, replication annotations, engine/vanilla calls are free (✅).
- You cannot raise the limits from a mod. You **can** free a lot of budget:
  - move data classes and their containers to **`GameLib`** (separate budget, also on clients);
  - move **server-only** logic into **child script modules** compiled at runtime with `ScriptModule.CompileScript` (separate budgets; clients never compile that code). Demonstrated on a large Workshop mod: **−18.5 %** of its limit-1 cost, same in-game behaviour;
  - inline instance methods that are called once, prefer members over local containers, reuse existing generic types.

---

## 2. The two limits

| | **Limit 1** (`#InitGlobals`) | **Limit 2** (static initializers) |
|---|---|---|
| Probe (1 unit) | `class P_i { ref array<ref P_i> m; }` (Muninn probe) | `static ref array<int> A_i = {i};` |
| Room left by vanilla in **Game** | **4,556** OK / 4,557 crash ✅ | **567** with the probe inside a class ✅ (Ravens reports 774 with their probe — gap unexplained ❓) |
| Room in **GameLib** | **≥ 30,000** (no ceiling found) ✅ | **1,364** ✅ |
| Room in a **child module** (server) | ≥ 20,000 ✅ | ≈ 819 three-element arrays ✅ |
| Symptom | Compiles. At startup: `Virtual Machine Exception` (`NULL pointer to instance`) in `Function: '#InitGlobals'` on a random vanilla line, then `Access violation` / `Application crashed!` | `Too many instructions per function` on vanilla files, then `Can't compile "Game" script module!` |

Facts about modules:
- Script modules: `core` = `scripts/Core`, `gameLib` = `scripts/GameLib`, `game` = `scripts/Game` (+ Workbench modules). A mod's `Scripts/Game/...` goes into `Game`; a mod's `Scripts/GameLib/...` goes into `GameLib` ✅.
- `Game` sees `GameLib`; `GameLib` does **not** see `Game` (no `SCR_*` classes, none of your components) ✅.
- Budgets are **per module** ✅: 6,000 probes in GameLib leave Game at 4,556.
- Client = server ✅: vanilla 4,556 / Insurgency Advanced 4,329 / modified Insurgency Advanced 4,371 on both.

Unrelated cap: **≈ 65,536 methods in one class**. Past it there is **no compile error**; calls return wrong values silently (`ScriptModule.Call` returns 0) or crash with `Access violation` ✅. Normal code never reaches it.

---

## 3. What costs limit-1 budget

1 **point** = 1 probe. One **unit** ≈ **0.07 point** (≈ 15 units = 1 point). Each row was isolated by adding 100 copies of a minimal pattern to vanilla and measuring the remaining room.

| Pattern | Cost | Status |
|---|---|---|
| A **new** engine generic type (`array<…>`, `map<…>`, `set<…>`) used anywhere in Game: member, `static`, parameter, **local variable** (even never initialised) | **1 point per distinct type**, once. 0 if the type already exists (vanilla, GameLib, another mod) | ✅ |
| Generic type **created in GameLib**, then used in Game | 0 | ✅ |
| Call to an **instance method of the mod** | 1 unit **per calling class** (same method called from 3 classes = 3 units) | ✅ |
| Call to a `static` method of the **same** class | 1 unit | ✅ |
| Call to a `static` method of **another** class | **0** | ✅ |
| Trivial method (empty, or `return <value or member>;`) already compiled when first called; or trivial `void` | 0 (otherwise 1 unit) | ✅ |
| `override` called only by the engine (`EOnFrame`, `OnPostInit`…); method referenced **only** by `CallLater` | 0 | ✅ |
| Operation on a **local or parameter** container: method call, `[i]`, `foreach` (= 2) | 1 unit per (function, variable, operation) | ✅ |
| `foreach` over a **member** container | 2 units per (function, member) | ✅ |
| Other operations on a **member** container (`Insert`, `Get`, `Count`, `[i]`…), even of a mod-defined type | 0 | ✅ |
| `modded class` of a vanilla class | ≈ 0.012 point × number of methods of that class, once | ⚠ |
| Class inheriting a vanilla class | 0 in one test, ≈ 0.07 in another | ❓ |

**Free** ✅: declaring classes, members, uncalled methods, constants, strings; inheritance; components; `[Attribute]`; `[RplProp]` / `[RplRpc]`; `Cast`, `FindComponent`, `new`; calls to engine or vanilla methods (static or on objects); literals; `GetGame()…` chains; `typename` arguments; `vector m[4]`; number of lines; `static` functions called from another class (+50,000 of them, all called at startup: no cost).

**Compile order** ✅: files in **alphabetical order of their path**, then top to bottom. "Already compiled" holds within a class, between classes of a file, and between files.

**Accuracy** ⚠: this model predicts **70–85 %** of measured costs (example: 44.5 predicted / 52 measured; 13.4 / 19). The remainder is inside method bodies, spread evenly, not isolated yet ❓. **Always measure before and after a refactor.**

## 4. What costs limit-2 budget

- Every `static` **array / object / `new`** initialised in its declaration (+ a little per element) ✅. According to Ravens also `const` arrays/objects inside functions and expensive default parameter values ⚠.
- **Free** ✅: `static int/float/bool = value`, `static const string` (20,000 `static int` accepted).
- Mechanism: all of a module's initializers go into **one generated function** (`#InitGlobals`) that has an instruction cap.

Fix pattern:
```c
// Costs limit-2 budget
static ref array<string> s_aNames = { "A", "B", "C" };

// Free: declared empty, built on first use inside a normal function
protected static ref array<string> s_aNames;
static array<string> GetNames()
{
	if (!s_aNames)
		s_aNames = { "A", "B", "C" };
	return s_aNames;
}
```

---

## 5. Ways to free budget (ranked)

| Lever | Works where | Measured gain |
|---|---|---|
| **Server-only logic → child module** (section 6) | dedicated server / Workbench; gain also applies to clients | Insurgency Advanced: 7 systems moved, **227 → 185 (−18.5 %)**, identical gameplay ✅ |
| **Data classes + their containers → GameLib**; container utilities in GameLib | everywhere | 100 types: 100 → **0** ✅ |
| **Inline instance methods called only once** into their caller | everywhere | 52 methods inlined in a 23-point mod: **23 → 19** (≈ 0.078 per method) ✅ |
| Instance method called from another class → `static` method taking the object as parameter | everywhere | ≈ 2.7 estimated on the same mod, not measured ❓ |
| Containers as **members** instead of locals/parameters; `for (int i…) m_a[i]` instead of `foreach` over a member; pure helpers → separate `static` utility class | everywhere | **1** measured (1.4 predicted) on the same mod ✅ |
| Reuse existing generic types (`array<int>`, `array<string>`, `array<IEntity>`…) | everywhere | 1 point per avoided type ✅ |
| Trivial accessors placed **before** their callers (file order) | everywhere | ≈ 0.07 each, rarely worth it |
| Limit 2: build static containers on first use (section 4) | everywhere | 1 per array ✅ |
| ~~Remove container calls on members~~ | — | ≈ 1 for 138 calls — not worth it ✅ |

Practical server advice: **one modset per mission type** instead of one huge modset keeps each configuration far from the limits.

---

## 6. Child script modules (server only)

### What works ✅
- `ScriptModule.CompileScript(GetGame().GetScriptModule(), text, out errorText, out errorLine)` compiles source text into a **child module** of `Game` **after startup**. Each child has **its own budgets** for both limits. Several children can live at once.
- Available on the **public dedicated server** and in the **Workbench** (Play). API doc: "developer builds (workbench or diag) and headless server". Never in a player-hosted game.
- The child sees the whole `Game` module (engine, vanilla `SCR_*`, your classes). `Game` does not know the child's classes → call it **by name**: `module.Call(null, "GlobalFunctionName", false, outReturn, p1 … p9)`.
- Passing objects, `string`, `int`, `float`, `bool`, `vector`, `array<string>`, `array<ref X>`, `map<string, bool>` through `Call` works. `CallLater` to a child function works. Nested call (child → Game → same child, during the first `Call`) works.
- **`protected` access**: refused directly; allowed from a child class that **inherits** the target class (read, write seen by Game, protected methods, statics, members added by `modded class`). `private` stays refused.
- Compile time: 300–1,000 lines → 1–8 ms. Grows ≈ quadratically with the number of types (5,000 probes 1 s, 20,000 probes 22 s): prefer several small children.
- **Clients never compile child code** (it lives outside `Scripts/`), so the budget freed in `Game` is freed for players too ✅.

### What does not work ✅
- `ScriptModule.LoadScript` on the public server: returns a non-null but **empty** module. Read the file yourself and use `CompileScript`.
- A child cannot define components, prefabs, `modded class`, RPCs or UI that `Game` uses; a child **cannot see another child** (only Game) → shared libraries stay in `Game`.
- Bridge signatures count in `Game` (a bridge parameter `array<ref X>` keeps that type in Game).

### Loader (in Game)
```c
// Child source lives OUTSIDE Scripts/, e.g. ChildScripts/MyLogic.c (not compiled at startup)
class TAG_Child
{
	protected static ref map<string, ref ScriptModule> s_mModules;	// keep modules alive

	static ScriptModule Get(string path)
	{
		if (!s_mModules)
			s_mModules = new map<string, ref ScriptModule>();
		ScriptModule m = s_mModules.Get(path);
		if (m)
			return m;

		FileHandle fh = FileIO.OpenFile(path, FileMode.READ);
		if (!fh)
			return null;
		string text;
		fh.Read(text, fh.GetLength());
		fh.Close();

		string errorText;
		int errorLine;
		m = ScriptModule.CompileScript(GetGame().GetScriptModule(), text, errorText, errorLine);
		if (!m)
		{
			Print("[TAG] compile " + path + ": " + errorText + " line " + errorLine.ToString(), LogLevel.ERROR);
			return null;
		}
		s_mModules.Insert(path, m);
		return m;
	}
}
```

### Two wiring patterns
**A. Same-name bridge** — replace the system's file with a class of the **same name** and the same public methods; each method calls a global function `TAGC_<System>_<Method>` in the child (returning `int`). The child holds the original code with classes renamed `TAGC_…` and a singleton. No other file changes. `out` parameters: the bridge creates the arrays, the child fills them.

**B. Subclass** (works for `modded class` and ordinary classes) — the class stays in Game (members, attributes, `RplProp`, `super.` calls, `CallLater` targets, engine callbacks, per-entity methods, statics used elsewhere). Its heavy methods become one `Call` passing `this`. The child declares `class TAGC_X : TargetClass` (never instantiated, only for `protected` access) with the original code as `static` methods taking the object:

```c
// Game side (stays in Scripts/Game)
modded class SomeManager
{
	override void HeavyUpdate()
	{
		int r;
		ScriptModule m = TAG_Child.Get("ChildScripts/TAG_SomeManager.c");
		if (!m || !m.Call(null, "TAGC_SM_HeavyUpdate", false, r, this))
			Print("[TAG] child call failed", LogLevel.ERROR);
	}

	// small public helper so the child can schedule work in Game
	void TAG_Later(int delayMs) { GetGame().GetCallqueue().CallLater(HeavyUpdate, delayMs, false); }
}

// Child side (ChildScripts/TAG_SomeManager.c)
class TAGC_SM : SomeManager
{
	static int Run(SomeManager m)
	{
		// original body here, using m.m_ProtectedMember, m.ProtectedMethod()
		if (m.m_aQueue.Count() > 0)
		{
			m.TAG_Later(1000);
		}
		return 1;
	}
}
int TAGC_SM_HeavyUpdate(SomeManager m) { return TAGC_SM.Run(m); }
```
- A `super.` call in the middle of an override splits into two `Call`s (before / after).
- Client-side code (HUD, map markers) stays in Game.
- Guard dedicated-server-only code with `System.IsConsoleApp()` if it must not run in the Workbench.

### Demonstration ✅
Insurgency Advanced (APL, by INF_MIke64), **tested locally only, never published or played online**. Overlay mod replacing files by path; 7 systems moved (mortar batteries, sense check, terrain index, territory persistence, counter-attack manager, ambient patrol manager, forest camps). Limit-1 room with the mod: 4,329 → 4,371 (**cost 227 → 185**), same on client and server. Full session played: mortar fire missions, counter-attacks, camp capture, persistence save/reload — no bridge failure.

---

## 7. GameLib

- Put files in `Scripts/GameLib/...`: separate budget (limit 1 ≥ 30,000, limit 2 1,364), compiled on clients too ✅.
- Best content: **pure data classes and their containers** (an `array<ref MyData>` created in GameLib is free in Game), container utilities, large pure static tables.
- Constraint: GameLib cannot reference any Game class.

---

## 8. Pitfalls met while doing this

- In text compiled by `CompileScript`, `if (!x) return -2; float f = …;` gave `Can't find variable 'f'` → always brace one-line `if`s. Same bug in normal files: a variable declared on the same line after a `return` is not found.
- `func` and `out` are reserved words (`Broken expression (missing ';'?)`).
- A local name cannot be redeclared in a **nested** block (`Multiple declaration of variable`); sibling blocks may reuse it.
- In a global function, `array<ref X>.Copy(...)` between parameter and local → `Types 'array<@X>' and 'array<X>' are unrelated` → copy element by element.
- Workbench "Reload game" keeps static variables (children reused, queues kept) → restart the Workbench for clean tests.
- A dedicated server can survive in the background without a window; kill it before each test (`taskkill /f /im ArmaReforgerServer.exe`).

---

## 9. How to measure (reproducible protocol)

1. **Probe mod**: a script-only mod whose `Scripts/Game/Probes.c` contains N probes. Generator:
```python
# gen_probes.py N > Probes.c   (limit 1)   |   add --l2 for limit-2 probes
import sys
n = int(sys.argv[1]); l2 = "--l2" in sys.argv
out = []
for i in range(n):
    if l2:
        out.append(f"class TAG_S{i} {{ static ref array<int> A = {{{i}}}; }}")
    else:
        out.append(f"class TAG_P{i} {{ ref array<ref TAG_P{i}> m; }}")
print("\n".join(out))
```
2. **Start a dedicated server with local, unpublished mods** (a `config.json` cannot reference unpublished mods). Run from the server's folder:
```
ArmaReforgerServer.exe -server "worlds/MP/MPTest.ent" -addonsDir "<Workbench addons>,<game addons>" -addons <GUID>,<GUID> -profile "<profile dir>" -maxFPS 60
```
Dependencies load automatically. A local copy wins over a Workshop copy with the same GUID.
3. **Verdict in seconds** in `console.log`: `Game successfully created.` = within budget; `Virtual Machine Exception` (limit 1) or `Too many instructions` / `Can't compile` (limit 2) = over.
4. **Bisect N** (≈ 12 starts, ≈ 2 minutes automated). Cost of a mod = room with its dependencies only − room with the mod.
5. Client check (optional, same result so far): the client compiles GameLib then Game before the main menu and logs `Game successfully created.`; it accepts `-addonsDir` / `-addons` for local mods.
6. To find **what** costs: generate 100 copies of a minimal pattern on top of vanilla and measure (that is how section 3 was built).

Community tools: **Muninn** (command-line measurer) and the Ravens cost table of Workshop mods.

---

## 10. Instructions for the AI assistant

When you write or refactor Enforce Script for Arma Reforger 1.9.x and the user cares about the script budget:

1. **Never** initialise a `static` array, map or object in its declaration. Build it on first use.
2. Before introducing a generic type (`array<ref X>`, `map<K, ref X>`, `set<X>`), check whether an existing type fits (`array<int>`, `array<string>`, `array<IEntity>`, `array<ref Managed>`…). Each new distinct type costs 1 point, even as a local variable.
3. Put pure data classes and their containers in `Scripts/GameLib/` when they need no Game class.
4. Do not split code into small **instance** methods that are called from a single place; inline them. Prefer `static` helpers in a **separate** utility class for code that does not use members.
5. Keep container operations on **members**; avoid repeating operations on locals/parameters across many functions; use `for` + `[i]` instead of `foreach` over a member in widely duplicated code.
6. Place trivial accessors before their first caller (alphabetical file order, then top to bottom).
7. For heavy **server-only** systems (AI, missions, persistence, calculations), propose a child module: source in `ChildScripts/`, loader in Game, wiring pattern A or B (section 6). Keep components, RPCs, `RplProp`, UI and `modded class` declarations in Game. Brace every one-line `if` in child code.
8. Do not claim a saving without a measurement: the model explains 70–85 %. Propose a before/after measurement (section 9).
9. Do not optimise blindly what is free: attributes, replication annotations, number of classes, components, plain engine/vanilla calls, number of lines.
10. Respect licences: modifying another author's scripts, even through a same-path overlay, is a modification (APL-ND forbids it); keep such work local unless the author agrees.

---

## 11. Open questions (help wanted)

- ❓ The 15–30 % of limit-1 cost not explained by the model (inside method bodies).
- ❓ Limit-2 room: 567 with a class-scoped probe vs 774 reported by Ravens.
- ❓ Cost of inheriting a vanilla class (0 or ≈ 0.07).
- ❓ Exact gain of "cross-class instance call → static with object parameter".
- ❓ Limit-1 ceiling of a child module (≥ 20,000 so far).
- ❓ Whether Bohemia plans per-addon modules or published/configurable limits.

Please share measurements (game version, mod GUIDs, room with/without) so the model can be improved.

---

## 12. Sources and credits

- Ravens / Muninn project (script limits design notes, cost table): github.com/ravens-arma/ravens, ravens-arma.github.io/ravens-data.
- Bohemia feedback: T200535 (static initializer limit), ARMD-85, ARGF-881 (limit 1).
- ArmaCommanderReforger PR #185 (moving statics out of the shared init).
- Arma Reforger Script API: `ScriptModule` (`CompileScript`, `LoadScript`, `Call`).
- Insurgency Advanced by INF_MIke64 (APL), used locally for the demonstration.
- Measurements: TFN modding team, 13–15 December 2026, Arma Reforger 1.9.0.42 (Windows dedicated server and client).
