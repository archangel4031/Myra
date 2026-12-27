# Pitfalls in Myra 2.0.0

Found by reading the source. Don't build on the assumed behavior.

## Death

- **`OnDeath` is server only.** The dead tag is a loose tag, which does not replicate. For client death visuals, react to `OnHealthChanged` with `New <= 0`, or use a multicast or GameplayCue.
- **Myra abilities can't activate while dead**, including ones triggered by `Myra.GameEvent.Death`. For a death reaction, override `CanActivateAbility` in C++ and call `UGameplayAbility::CanActivateAbility` in place of `Super`.
- **The death event can repeat** when an already dead target takes more damage. Guard against re-entry.
- **`Respawn()` does not restore** collision, movement, input or PawnData grants. See [setup.md](setup.md#death-and-respawn).

## Declared but not wired up

| Item | Reality | Do instead |
| --- | --- | --- |
| `Myra.State.BlockAllAbilities` | Not checked | Add it to each ability's Activation Blocked Tags |
| `Myra.State.AbilityActivating`, `Spawning`, `Myra.GameEvent.FullHeal`, `Myra.GameplayEvent.*` | Never applied or sent | Apply or send them yourself |
| Settings `DeadTag`, `AbilityActivatingTag`, `DefaultAttributeInitEffect`, `bDefaultToPlayerStateASC` | Never read | Set values on the pawn component or PawnData. Death always uses `Myra.State.Dead` |
| `AdditionalBlockTags` | Never read | Activation Blocked Tags |
| `AMyraPlayerState::OnAbilityActorInfoSet()` | Never called | `OnAbilitySystemInitialized()` on the avatar |

## Names that don't exist

Older docs mention these. Don't generate them:
`OnDeathEvent`, `GetMyraCharacter()`, `PlayAbilityMontage()` (use the Play Montage And Wait task), `UMyraAbilitySystemBlueprintLibrary`, `OnDeath(AActor* Killer)`, a Content Browser "Myra" category.

## Attribute generator

- `bGenerateDamageHealingLogic` is ignored. Every meta attribute gets a `// TODO` stub that zeroes it, so write the conversion yourself.
- Enter names as letters, numbers and underscores only.

## Multiplayer

- Use `OnHealthChanged`, or `GetGameplayAttributeValueChangeDelegate(Attribute)`, for client UI. `OnAttributeChanged` is driven by `PostAttributeChange`, which may not run on clients. Test with two players before relying on it.
- Ability set tracking lives on the server. Call `RemoveAbilitySet` there.

## Check before relying on

These follow from engine behavior and have not been tested in this project.

- **`WaitInputPress` / `WaitInputRelease` tasks may never fire**, because Myra's input path does not call `InvokeReplicatedEvent`.
- **The init-effect duplicate guard may miss Instant effects**, which return no valid handle. Use exactly one init path.
- **The `InputTag` picker is filtered to `Input.*`** and may not list `Myra.Input.*`. If so, add your own `Input.*` tags and use them in both the ability set and the input config.
