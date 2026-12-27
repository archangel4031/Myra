# Myra: guide for AI coding agents

Myra is a Gameplay Ability System (GAS) plugin for Unreal Engine that follows Lyra patterns in a simpler form.
**Plugin 2.0.0 · Unreal Engine 5.9** · Requires `GameplayAbilities` and `EnhancedInput`.

Use this file for work on a game that **uses** Myra.

## Read next

| Task | File |
| --- | --- |
| Set up a project, character, input, attributes, respawn | [Docs/AI/setup.md](Docs/AI/setup.md) |
| Look up classes, functions, events, tags | [Docs/AI/api.md](Docs/AI/api.md) |
| Before writing death, multiplayer, UI or generator code | [Docs/AI/pitfalls.md](Docs/AI/pitfalls.md) |

If these docs disagree with the headers in `Source/Myra/Public`, the headers win.

## Rules

1. **Extend, don't edit.** Put game code in the game module and subclass Myra classes. Change plugin source only if the user asks.
2. **Get the ASC through the avatar:** `GetMyraAbilitySystemComponent()`. Never use `OwnedAbilitySystemComponent` directly, because it is inactive when the ASC lives on the PlayerState.
3. **Grant abilities through Myra** (`UMyraAbilitySet`, `GrantAbilitySet`, `GiveAbilityWithInputTag`). The engine's Give Ability node sets no input tag, so input silently does nothing.
4. **Change GAS state on the server only:** grants, removals, effects, levels, respawn. Start any new `BlueprintCallable` mutator with an `IsOwnerActorAuthoritative()` early return and a warning log.
5. **Damage and healing go through the `Damage` / `Healing` meta attributes.** Lowering `Health` directly never triggers death.
6. **One attribute init path per pawn** (AbilitySet, PawnData *or* PawnAbilityComponent).
7. **AI pawns set `bUsePlayerStateASC = false`.**
8. **You cannot author `.uasset` files.** For data assets, Blueprints and Gameplay Effects, give the user exact editor steps.

## Class map

| Class | Role |
| --- | --- |
| `AMyraCharacter` (abstract), `AMyraPawn` | Avatar bases. Thin shells over the two components below |
| `UMyraPawnAbilityComponent` | ASC resolution, init, death, respawn |
| `UMyraPawnExtensionComponent` | Applies PawnData, binds input |
| `AMyraPlayerState` | Holds the ASC across respawns (multiplayer) |
| `UMyraAbilitySystemComponent` | Grants, input routing, UI queries, events |
| `UMyraGameplayAbility` | Base for abilities |
| `UMyraBaseAttributeSet` / `UMyraDefaultAttributeSet` | Base set / Health, MaxHealth, Damage, Healing |
| `UMyraAbilitySet`, `UMyraPawnData`, `UMyraInputConfig`, `UMyraAttributeDefinition` | Data assets |
