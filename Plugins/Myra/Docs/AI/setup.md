# Setup and recipes

## Install

1. Copy `Plugins/Myra` into the project's `Plugins/` folder. A Blueprint-only project needs one C++ class added first.
2. Regenerate project files and build (Development Editor).
3. Add dependencies to the game module's `Build.cs`:

```csharp
PublicDependencyModuleNames.AddRange(new string[] {
    "Myra", "GameplayAbilities", "GameplayTags", "GameplayTasks", "EnhancedInput"
});
// Also add "DeveloperSettings" if you include MyraDeveloperSettings.h
```

## Choose where the ASC lives

| | PlayerState ASC (default) | Pawn-owned ASC |
| --- | --- | --- |
| For | Multiplayer players | Single player, AI |
| `bUsePlayerStateASC` | `true` | `false` |
| Ability sets go on | `AMyraPlayerState::DefaultAbilitySets` | `UMyraPawnAbilityComponent::DefaultAbilitySets` |
| Game Mode | PlayerState Class = an `AMyraPlayerState` subclass | No change |

`UMyraPawnData::AbilitySets` works with both.

## Editor checklist

Create data assets with **Add → Miscellaneous → Data Asset**, then pick the class.

1. Blueprint subclass of `AMyraCharacter` or `AMyraPawn`.
2. `UMyraAbilitySet`: abilities (with `InputTag`), extra attribute sets, startup effects.
3. `UMyraInputConfig`: `AbilityInputActions` (Input Action + tag).
4. `UMyraPawnData`: ability sets, `InputConfig`, `DefaultInputMappings`.
5. Assign the PawnData on the pawn's `PawnExtensionComponent`.
6. Instant `GE_Init` with **Override** modifiers, `MaxHealth` before `Health`.

Don't list the same ability set in two places. The duplicate is ignored with a warning.

## C++ character

```cpp
#include "Character/MyraCharacter.h"
#include "MyCharacter.generated.h"

UCLASS()
class MYGAME_API AMyCharacter : public AMyraCharacter
{
    GENERATED_BODY()

protected:
    virtual void OnAbilitySystemInitialized() override; // C++ only
    virtual void OnDeath_Implementation(APawn* DeadPawn) override;
};
```

Call `Super` in both. On clients, abilities may not have replicated yet when init runs.
Blueprints can bind `OnPawnReadyToInitialize` on the `PawnExtensionComponent` instead.

## Ability

```cpp
#include "AbilitySystem/MyraGameplayAbility.h"

void UGA_Fireball::ActivateAbility(const FGameplayAbilitySpecHandle Handle,
    const FGameplayAbilityActorInfo* ActorInfo,
    const FGameplayAbilityActivationInfo ActivationInfo,
    const FGameplayEventData* TriggerEventData)
{
    if (!CommitAbility(Handle, ActorInfo, ActivationInfo)) // cost + cooldown
    {
        EndAbility(Handle, ActorInfo, ActivationInfo, true, true);
        return;
    }

    // Ability logic. If it is latent, call EndAbility when the task finishes.
    EndAbility(Handle, ActorInfo, ActivationInfo, true, false);
}
```

Defaults are `LocalPredicted` and `InstancedPerActor`. `ActivationPolicy` is `OnInputTriggered`, `OnGranted` or `OnSpawn` (the last two currently behave the same).

To grant one ability at runtime (server):

```cpp
ASC->GiveAbilityWithInputTag(UGA_Fireball::StaticClass(), 1,
    MyraGameplayTags::Myra_Input_Ability_Slot1); // Tags/MyraNativeGameplayTags.h
```

## Native input (move, look, jump)

Ability input binds automatically from PawnData. Bind native actions yourself:

```cpp
#include "Character/MyraInputComponent.h"
#include "Character/MyraPawnExtensionComponent.h"
#include "DataAssets/MyraPawnData.h"
#include "Tags/MyraNativeGameplayTags.h"

void AMyCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
    Super::SetupPlayerInputComponent(PlayerInputComponent);

    UEnhancedInputComponent* Input = Cast<UEnhancedInputComponent>(PlayerInputComponent);
    const UMyraPawnData* Data = PawnExtensionComponent ? PawnExtensionComponent->PawnData.Get() : nullptr;
    if (Input && Data)
    {
        UMyraInputComponent::BindNativeAction(Input, Data->InputConfig,
            MyraGameplayTags::Myra_Input_Move, ETriggerEvent::Triggered,
            this, &AMyCharacter::HandleMove);
    }
}
```

Add the action with that tag to `NativeInputActions`.

## Damage, healing, shields

- Damage GE: **Add** to `MyraDefaultAttributeSet.Damage`. Healing GE: **Add** to `Healing`.
- Shield: override `ModifyDamageBeforeApplication(InDamage, OutDamage)` on the character, pawn or PlayerState. Reduce the shield, set `OutDamage` to the remainder (0 is fine) and return `true`.

## Custom attributes

1. Create a `UMyraAttributeDefinition`. `AttributeSetName = Mana` generates `UMyraManaAttributeSet`.
2. **Tools → Myra → Attribute Set Wizard**, pick the asset, generate.
3. Close the editor, run `CleanUEBuild.ps1` if present, regenerate project files, build.
4. Add the class to an ability set's `GrantedAttributeSets`.

Files are written **inside the plugin** (`.../AbilitySystem/CustomAttributeSets/`). Back them up before updating Myra. Overwrite replaces hand edits.
Don't redeclare Health, MaxHealth, Damage or Healing. Read [pitfalls.md](pitfalls.md#attribute-generator) first.

## Death and respawn

Death starts when damage takes Health to 0. Assign `RespawnGameplayEffect` (Override Health) on `UMyraPawnAbilityComponent`.

**Recommended for PlayerState ASC:** destroy the pawn, restart the player, then call `Respawn()` on the **new** pawn's component (server, after possession). This is required: the dead tag stays on the PlayerState ASC, and if it is left there the next death does not fire.

```cpp
GameMode->RestartPlayer(Controller);
if (APawn* NewPawn = Controller->GetPawn())
{
    if (UMyraPawnAbilityComponent* Comp =
        UMyraPawnAbilityComponent::FindPawnAbilityComponent(NewPawn))
    {
        Comp->Respawn();
    }
}
```

Release the old pawn first (unpossess, then destroy or set a lifespan), or `RestartPlayer` keeps it.

**Reviving the same pawn** needs more than `Respawn()`:

- Turn collision and movement back on (`OnDeath` disabled them).
- With a PlayerState ASC, death also removed PawnData grants and input. Call `HandleAvatarSet()` on the extension component (server), then `SetupPlayerInputComponent(InputComponent)` for the locally controlled player.
