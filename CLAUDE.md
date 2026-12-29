# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with
code in this repository.

## What this repo is

A Core Keeper mod that adds one chat command, `/refillboulders`, restoring
every currently loaded ore boulder to full health. An ore boulder has no
separate yield counter — its remaining ore *is* its `HealthCD.health`, so
topping the health back up refills the boulder. One CoreLib server command
handler against Pugstorm's `CoreKeeperModSDK`. No content of its own; hard-
depends on CoreLib for command registration. Personal-use, non-commercial
(Pugstorm EULA).

The parent `../CLAUDE.md` holds the mod-agnostic SDK/CrossOver guidance
shared with the sibling mods.

## Build and deploy

```bash
source .envrc           # or, from a worktree: source ../../../.envrc && source .envrc
../utils/build.sh       # Unity batchmode build; on Darwin auto-runs install-macos.sh
                        # from a worktree: ../../../utils/build.sh
```

Unity Editor must be closed (it locks the project). `utils/link.sh` symlinks
the repo's `unity/` mirror into `$SDK_PATH/Assets/`: one **directory** symlink
for `unity/RefillOreBoulders/`, plus the file symlinks for the Assets-level
files beside it (`RefillOreBoulders.asset`, `.asset.meta`, `.meta`).
`build.sh` invokes it idempotently on every run, so worktree switches and
repo moves self-heal.

**Concurrent-build / shared-SDK caveat:** all sibling mods share one
`CoreKeeperModSDK` clone with a single `UnityLockfile`. If another session is
building, wait for the lock to release — do not kill it.

No automated tests — verification is a manual in-game check: run
`/refillboulders` near a mined-down ore boulder and confirm it reports back
to full health, run it again with nothing damaged and confirm it reports
`No damaged ore boulders loaded.`, and confirm `/help refillboulders` shows
the command's description.

## Architecture

Two runtime classes, plus the shared editor helpers symlinked in from
`../utils/`:

- **`RefillOreBouldersMod` (`IMod`)** — bootstrap. `EarlyInit()` loads
  CoreLib's `CommandModule` and registers this mod with it
  (`CommandModule.AddCommands`); CoreLib then discovers
  `RefillBouldersCommand` by scanning the loaded mods' assemblies — the
  game's `API.Reflection.GetTypes` ignores the mod id it is given — no explicit
  handler registration call is needed beyond that. `IsHostOrSinglePlayer`
  (`Manager.ecs?.ServerWorld != null`) is the shared guard the command uses
  to refuse running on a pure client. It is defence-in-depth, not a real
  gate: `IServerCommandHandler.Execute` only ever runs from inside
  `CommandModule.ServerHandleCommand`, which only ever runs on the process
  that owns the `ServerWorld`, so the guard can never actually observe
  `false` where it is reached — do not read it as evidence that only the
  host can invoke the command.
- **`RefillBouldersCommand` (`IServerCommandHandler`, in `Commands/`)** — the
  whole feature. Builds an `EntityQuery` for
  `ComponentType.ReadOnly<RequiresDrillCD>()` +
  `ComponentType.ReadWrite<HealthCD>()`, walks every matching entity, skips
  ones at `health <= 0` (already mid-destruction — reviving one would leave
  a half-destroyed boulder in an inconsistent state) or already at
  `maxHealth`, and sets the rest to `maxHealth`. `sender` (the invoking
  player entity) is deliberately unused — the command's scope is "everything
  currently loaded", not "everything near the player".

### Why `RequiresDrillCD` needs no ObjectID list

`RequiresDrillCD` is added by exactly one converter,
`DestructibleObjectConverter`, when `DestructibleObjectAuthoring.requiresDrill`
is set on the prefab. Of the 179 prefabs carrying `DestructibleObjectAuthoring`
on 1.3.1.3, exactly 12 set `requiresDrill: 1` — the ten ore boulder types
(Copper, Tin, Iron, Gold, Scarlet, Octarine, Galaxite, Solarite, Pandorium,
Relucite) plus two scene variants. Amber Boulder and Crystal Meteor Boulder are
`DestructibleObject` too but deliberately do *not* set `requiresDrill`, so they
never match. The query therefore already selects exactly and only ore boulders —
a hardcoded ObjectID list would be redundant today and would silently miss any
future ore tier that follows the same authoring pattern.

### Why `IncludeDisabledEntities` is mandatory, not defensive

Core Keeper's `DisableEntitiesSystem` disables entities farther than 100 tiles from
every player's camera (109 for those without a `PhysicsVelocity`, boulders
included) while keeping them *loaded* out to the player's `KeepAreaLoadedCD` radius
(`KeepLoadedRadius` 300 tiles). Without
`EntityQueryOptions.IncludeDisabledEntities` the query would only ever see the
boulders inside that radius, not the full load bubble. (Until 2026-12-29 this
section gave the distance as 40 tiles, after the constant
`DISTANCE_FROM_PLAYER_TO_UPDATE_ENTITY`, which is not what the game uses here.)

### Why direct `EntityManager` writes are safe here

CoreLib's `CommandCommSystem` (which dispatches to registered
`IServerCommandHandler`s) is itself a `PugSimulationSystemBase`, and command
handlers run from inside its `OnUpdate` — i.e. on the `ServerWorld` main
thread, inside the ECS frame, not from some background thread or a Harmony
patch reached through unrelated code paths. Writing component data
(`SetComponentData`) from there is sound. Creating or destroying entities
through `EntityManager` would be possible too — the handler runs outside any
iteration, and CoreLib creates its own reply entities from that very call — but
the command tops up health rather than spawning a fresh boulder entity.

### Why `requiredOn: 1`, even though `0` would fit the loader better

On loader semantics alone this mod wants `None` (`0`). It changes neither the
item nor the recipe database, so there is no client/server divergence to
protect against, and the flags are **crossed**: a `Server` flag makes the
*client* demand the mod on the server, a `Client` flag makes the *server*
demand it on the client (parent `../CLAUDE.md` § SDK quirks has the full
explanation). Either one blocks joining a world that simply doesn't run this
mod, which nothing here justifies.

`0` is nevertheless not publishable. `requiredOn` carries **two unrelated
meanings** in this toolchain: loader enforcement, and the mod.io "Application
Type" catalogue tag that `CLIPublishHelper` derives from it
(`utils/CLIPublishHelper.cs`, `EnsureTagThenUpload`). With `0` no
Application-Type tag exists at all, the publish aborts with *"metadata.requiredOn
is None … set it to 1 (Client), 2 (Server) or 3 (ClientAndServer)"*, and a mod
without that tag would be invisible to mod.io's filters. Note CoreLib itself
ships `requiredOn: 0` — it is a legitimate loader value; it is only the publish
path that cannot express it.

Of the three permitted values `1` (Client) does the least damage: it leaves
*joining* other people's servers unrestricted, and confines the one enforcement
it does create to players joining **your** world, which you control as host.
`2` would block you from every server lacking the mod, and `3` does both. The
cost is that the catalogue reads "Client" while the command actually executes
server-side — `modio-description.md` states the real requirement in prose, so
players are not misled.

If this ever deserves a proper fix, it is decoupling the two meanings: give
`CLIPublishHelper` its own environment variable for the Application-Type tag
(as it already has `CK_MODIO_TYPE` for the Type group) so `requiredOn` can go
back to expressing enforcement only. That touches shared `utils/` used by every
sibling mod, which is why it was not done as a side effect of publishing this
one.

### Scaffolding gotcha: CoreLib is not on the generated asmdef

This mod was scaffolded with `utils/new_mod.py --corelib`. That flag adds the
CoreLib *loader dependency* to the ModBuilderSettings `.asset`
(`dependencies: - modName: CoreLib`), which is what makes the loader require
CoreLib to be present — but the generated runtime `.asmdef` is emitted from a
fixed reference list that has no CoreLib entry. Without adding `"CoreLib"` to
the asmdef's `references` by hand, `using CoreLib.Submodule.Command;` fails
to compile with `CS0246`.

`unity/` is the canonical source — a 1:1 mirror of the SDK's `Assets/` tree
holding every file the Editor generates for the mod: the `.cs` sources, both
`.asmdef` files, the ModBuilderSettings `.asset`, and all `.meta` GUID
carriers.

## macOS / CrossOver

Deployed through the fake-mod.io workaround (see parent `../CLAUDE.md`). This
mod's fake mod.io ID is **`9999989`**; the siblings must differ, and the IDs
already taken are the `FAKE_MOD_ID` lines in the sibling `*/.envrc.example`
files — the same source `../utils/new_mod.py` reads to allocate the next. Do not
open the in-game Mods menu while a fake-ID install is active; re-run
`../utils/build.sh` after any visit to it, because merely opening it unregisters
the install even though its files stay.

## Publishing to mod.io

Not yet published — the real mod ID in
`unity/RefillOreBoulders/Editor/RefillOreBoulders_modio.asset` is still `0`.
When publishing, `../utils/upload.sh` uses the shared
`CoreKeeperModUtils.CLIPublishHelper.PublishVerified` Editor class the same way as every
sibling mod: the version comes from the topmost `## [x.y.z]` entry of
`CHANGELOG.md`. The profile logo is `unity/RefillOreBoulders/Editor/logo.png` —
a 1024×1024 transparent PNG made with the family logo pipeline (parent
`../CLAUDE.md` § Logo / branding). Its per-mod gesture is a golden cornucopia
pouring ore down into a teal boulder; the chosen white/black source pair and the
rejected candidates are kept in `sources/` under the family naming convention.
Note for any future logo work here: `CLIPublishHelper` only rejects a *missing*
logo asset, never a placeholder one, so the scaffold's 64×64 grey square would
have published silently had it not been replaced. Set the mod.io profile type
tag to **`Script`** (an `Asset` tag silently disables the mod's scripts).

## Conventions

- Commit messages: Conventional Commits (`type(scope): subject`), imperative,
  no emoji.
- Documentation files (`CLAUDE.md`, `README.md`, `docs/`) are English; chat
  answers are German.
- Prefer `git commit --amend` / `git reset --soft` over fix-up commits on a
  personal branch, and `git rebase` over `git merge`.
