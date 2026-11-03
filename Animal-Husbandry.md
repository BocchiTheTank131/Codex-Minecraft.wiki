# Animal husbandry

Livestock supplies food and materials. Keep animals on loaded, safe terrain and leave room for a young animal before breeding. Resource clocks advance during simulation, not while the game is closed.

| Animal | Natural health | Accepted breeding food | Death drops |
|---|---|---|---|
| Cow | 10 | Wheat | 1–2 Raw Beef and 1 Leather |
| Pig | 8 | Carrot, Potato or Beetroot | 1–2 Raw Pork |
| Sheep | 8 | Wheat | 1–2 Raw Mutton, plus 1 Wool if unsheared |
| Chicken | 4 | Seeds, Beetroot Seeds, Pumpkin Seeds or Melon Seeds | Adult: 1 Raw Chicken and 1 Feather; burning chicken yields Cooked Chicken |

Health values describe natural/young-animal initialization; summon/encounter setup can differ. Drop admission is transactional; a full drop/recovery capacity can prevent a kill from completing rather than silently destroy its items.

## Breeding and resources

Feed two healthy adults of the same species with the accepted food. They need to be within five blocks and eligible for breeding. Love state lasts 30 seconds, successful breeding gives parents a 300-second cooldown, and young animals mature over 1,200 simulated seconds. Population/clearance limits can reject a baby; these are not unlimited instant breeding machines.

Shears produce **two Wool** from an eligible unsheared adult sheep. The sheep starts a 180-second regrowth clock and must be over Grass to regrow. Feeding a sheared sheep can shorten its remaining wool wait. The game does not implement separate naturally colored wool families here.

An adult cow with its resource clock ready can turn a held Bucket into Milk Bucket; output capacity must be accepted. Adult chickens lay an Egg when ready, then wait 300–599 simulated seconds. A baby is not an immediate milk/egg resource producer.

## Unpublished v2.20.1 presentation and movement

The current candidate adds distinct voxel pigs/cows, young-animal proportions, movement-driven diagonal strides, turning and bounded body-collision/step movement. Loaded terrain is required, and fences/walls/gates are guarded against step jumps. Sheep, chickens, pillagers and the four billboard hostiles do not receive this follow-up's model changes. Diets, breeding, resources and health are retained. These candidate features are not part of the published v2.20.0 binary.

## Related pages

[Farming](Farming) · [Mobs](Mobs) · [Survival Mechanics](Survival-Mechanics) · [Combat](Combat)

## Sources

[src/Survival.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Survival.cpp)
