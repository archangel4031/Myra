# API reference

Headers are under `Source/Myra/Public`.

## `UMyraAbilitySystemComponent`

`AbilitySystem/MyraAbilitySystemComponent.h`

**Grants (server)**

| Function | Notes |
| --- | --- |
| `GrantAbilitySet(Set, SourceObject)` → bool | `false` if already granted or not authority |
| `RemoveAbilitySet(Set)` | Removes its abilities, effects and spawned attribute sets |
| `GiveAbilityWithInputTag(Class, Level, Tag)` → spec handle | No duplicate check |
| `SetAbilityInputTag(Handle, Tag)` / `ClearAbilityInputTag(Handle)` | Replaces or clears all dynamic source tags |
| `ApplyEffectToSelf(EffectClass, Level)` | |
| `SetGrantedAbilityLevelByClass(Class, Level)` → count | Includes subclasses |
| `SetGrantedAbilityLevelByAbilityTag(Tag, Level)` → count | Matches the ability's asset tags |

**Input** (tags match exactly)

- `AbilityInputTagPressed(Tag)` / `AbilityInputTagReleased(Tag)`: void, used by Enhanced Input. Keep them void.
- `TryActivateAbilityByInputTag(Tag)` → bool.

**UI queries**

| Function | Notes |
| --- | --- |
| `GetAttributeValue(Attribute)`, `HasAttribute(Attribute)` | |
| `GetGrantedAbilityInfos()` | `FMyraGrantedAbilityInfo`: `AbilityCDO`, `InputTag`, `AbilityLevel`, `SpecHandle`, `CooldownEffectClass`, `CostEffectClass`, `CooldownGrantedTags`. Myra abilities only |
| `GetGrantedAbilityCDOByInputTag(Tag)` | |
| `GetAbilityCostByInputTag(Tag)` | Absolute value of the first non-zero modifier |
| `GetAbilityCooldownDurationByInputTag(Tag)` / `...RemainingByInputTag(Tag)` | Seconds |
| `GetCooldownRemainingByGrantedTag(s)` | Tags the effect grants to the owner |
| `GetCooldownRemainingByAssetTag(s)` | Tags on the effect itself |
| static `GetCooldownDurationFromGEClass`, `GetCostMagnitudeFromGEClass` | `-1` means unresolved (e.g. SetByCaller). Cost keeps its sign |

## `UMyraGameplayAbility`

`GetMyraPawn()`, `GetMyraAbilitySystemComponent()`, `GetMyraPawnAbilityComponent()`, `HasAbilityTag(Tag)`, `GetAbilityCostAmount()`, `GetAbilityCooldownDuration()`, `GetAbilityCooldownTimeRemaining()` (needs an instance, not the CDO).

`CanActivateAbility` runs the engine checks, then fails if the avatar's Myra component reports Health ≤ 0.

## Avatars

`AMyraCharacter` and `AMyraPawn`: `GetMyraAbilitySystemComponent()`, `GetHealth()`, `GetMaxHealth()`, `GetHealthPercent()`, `IsAlive()`, `IsDead()`, `IsUsingPlayerStateAbilitySystem()`.

| Event | Signature | Runs on |
| --- | --- | --- |
| `OnHealthChanged` (delegate) | `(APawn*, float Old, float New)` | Server and clients |
| `OnDeath` (BlueprintNativeEvent) | `(APawn* DeadPawn)` | Server only |
| `OnGameplayEffectExecuted` | `(const FMyraGEExecutedInfo&)` | Server only |
| `ModifyDamageBeforeApplication` | `bool (float InDamage, float& OutDamage)` | Server |

`UMyraPawnAbilityComponent`: `FindPawnAbilityComponent(Actor)`, `Respawn()`, `IsAbilitySystemInitialized()`, `bUsePlayerStateASC`, `DefaultAbilitySets`, `DefaultAttributeInitEffect`, `RespawnGameplayEffect`.

## ASC delegates

| Delegate | Use |
| --- | --- |
| `OnAttributeChanged (Attribute, Old, New)` | Server-side reactions. For client UI see [pitfalls.md](pitfalls.md#multiplayer) |
| `OnGameplayEffectAttributeExecuted (Info)` | Server only. `Info`: `Attribute`, `NewValue`, `Magnitude`, `Instigator`, `EffectCauser`, `EffectTags` |

## Attribute sets

Custom sets derive from `UMyraBaseAttributeSet` so they reach the ASC delegates. Call `Super` in `PostAttributeChange` and `PostGameplayEffectExecute`.

## Native tags

`#include "Tags/MyraNativeGameplayTags.h"`, namespace `MyraGameplayTags`. The C++ name is the tag with dots replaced by underscores (`Myra.State.Dead` → `Myra_State_Dead`).

| Group | Tags |
| --- | --- |
| Used by Myra itself | `Myra.State.Dead`, `Myra.GameEvent.Death` |
| Input | `Myra.Input.Ability.Slot1`-`Slot4`, `.Confirm`, `.Cancel`; `Myra.Input.Move`, `.Look`, `.Jump`, `.Attack`, `.AbilityPrimary`, `.AbilitySecondary` |
| Labels for your logic | `Myra.State.*`, `Myra.Ability.*`, `Myra.Effect.*`, `Myra.GameplayEvent.*` (not `Death`) |

Label tags do nothing until your abilities, effects or code use them. Define game-specific tags in the game module or Project Settings, not in the plugin.

## Project settings

**Project Settings → Plugins → Myra**. Only `DefaultReplicationMode` (default `Mixed`) currently has an effect.
