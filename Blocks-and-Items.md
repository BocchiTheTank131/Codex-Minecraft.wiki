# Blocks & Items Catalog

> Comprehensive reference of all 365 registered items and 355 block types.

## Catalog Overview

Voxel Frontier features **365 registered items** and **355 block base types**.

In the engine, blocks are represented as **32-bit state values**:
* **Low 16 bits**: Stable block base type ID.
* **High 16 bits**: Block properties (facing direction, power state, stair connection, half, open/closed).

![Item and Creative Inventory](https://raw.githubusercontent.com/BocchiTheTank131/Codex-Minecraft/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/docs/images/equipment-creative.png)

*Historical equipment inventory capture; this image predates the current item-preview pipeline.*

See the separate [Block Reference](Block-Reference) for all 355 base block types. Use browser Find to locate a name or ID.

## Master Item Catalog (IDs 1 to 365)

| ID | Item Name | Save ID | Max Stack | Tool Kind | Tier | Durability | Food / Sat | Attack Dmg (Cooldown) | Placed Block | Fuel (Sec) |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | **Grass** | 1 | 64 | None | - | - | - | - | Grass | - |
| 2 | **Dirt** | 2 | 64 | None | - | - | - | - | Dirt | - |
| 3 | **Stone** | 3 | 64 | None | - | - | - | - | Stone | - |
| 4 | **Sand** | 4 | 64 | None | - | - | - | - | Sand | - |
| 5 | **Log** | 5 | 64 | None | - | - | - | - | Log | - |
| 6 | **Leaves** | 6 | 64 | None | - | - | - | - | Leaves | - |
| 7 | **Water** | 7 | 64 | None | - | - | - | - | Water | - |
| 8 | **Coal Ore** | 8 | 64 | None | - | - | - | - | Coal Ore | - |
| 9 | **Iron Ore** | 9 | 64 | None | - | - | - | - | Iron Ore | - |
| 10 | **Gold Ore** | 10 | 64 | None | - | - | - | - | Gold Ore | - |
| 11 | **Copper Ore** | 11 | 64 | None | - | - | - | - | Copper Ore | - |
| 12 | **Diamond Ore** | 12 | 64 | None | - | - | - | - | Diamond Ore | - |
| 13 | **Planks** | 13 | 64 | None | - | - | - | - | Planks | - |
| 14 | **Stick** | 14 | 64 | None | - | - | - | - | - | - |
| 15 | **Crafting Table** | 15 | 64 | None | - | - | - | - | Crafting Table | - |
| 16 | **Torch** | 16 | 64 | None | - | - | - | - | Torch | - |
| 17 | **Wood Pickaxe** | 17 | 1 | Pickaxe | 1 | 60 | - | 3.75 (0.58s) | - | - |
| 18 | **Stone Pickaxe** | 18 | 1 | Pickaxe | 2 | 132 | - | 5 (0.58s) | - | - |
| 19 | **Iron Pickaxe** | 19 | 1 | Pickaxe | 3 | 251 | - | 6.25 (0.58s) | - | - |
| 20 | **Wood Axe** | 20 | 1 | Axe | 1 | 60 | - | 6 (0.85s) | - | - |
| 21 | **Stone Axe** | 21 | 1 | Axe | 2 | 132 | - | 8 (0.85s) | - | - |
| 22 | **Iron Axe** | 22 | 1 | Axe | 3 | 251 | - | 10 (0.85s) | - | - |
| 23 | **Wood Shovel** | 23 | 1 | Shovel | 1 | 60 | - | 3 (0.48s) | - | - |
| 24 | **Stone Shovel** | 24 | 1 | Shovel | 2 | 132 | - | 4 (0.48s) | - | - |
| 25 | **Iron Shovel** | 25 | 1 | Shovel | 3 | 251 | - | 5 (0.48s) | - | - |
| 26 | **Seeds** | 26 | 64 | None | - | - | - | - | - | - |
| 27 | **Wheat** | 27 | 64 | None | - | - | - | - | - | - |
| 28 | **Bread** | 28 | 64 | None | - | - | 5 / 6 | - | - | - |
| 29 | **Raw Meat** | 29 | 64 | None | - | - | 3 / 1.8 | - | - | - |
| 30 | **Raw Beef** | 30 | 64 | None | - | - | 3 / 1.8 | - | - | - |
| 31 | **Raw Pork** | 31 | 64 | None | - | - | 3 / 1.8 | - | - | - |
| 32 | **Wool** | 32 | 64 | None | - | - | - | - | - | - |
| 33 | **Cooked Beef** | 33 | 64 | None | - | - | 7 / 11.2 | - | - | - |
| 34 | **Cooked Pork** | 34 | 64 | None | - | - | 7 / 11.2 | - | - | - |
| 35 | **Cobblestone** | 35 | 64 | None | - | - | - | - | Cobblestone | - |
| 36 | **Stone Bricks** | 36 | 64 | None | - | - | - | - | Stone Bricks | - |
| 37 | **Bricks** | 37 | 64 | None | - | - | - | - | Bricks | - |
| 38 | **Glass** | 38 | 64 | None | - | - | - | - | Glass | - |
| 39 | **Gravel** | 39 | 64 | None | - | - | - | - | Gravel | - |
| 40 | **Clay** | 40 | 64 | None | - | - | - | - | Clay | - |
| 41 | **Snow** | 41 | 64 | None | - | - | - | - | Snow | - |
| 42 | **Snow Block** | 42 | 64 | None | - | - | - | - | Snow Block | - |
| 43 | **Birch Planks** | 43 | 64 | None | - | - | - | - | Birch Planks | - |
| 44 | **Birch Log** | 44 | 64 | None | - | - | - | - | Birch Log | - |
| 45 | **Birch Leaves** | 45 | 64 | None | - | - | - | - | Birch Leaves | - |
| 46 | **Cactus** | 46 | 64 | None | - | - | - | - | Cactus | - |
| 47 | **Furnace** | 47 | 64 | None | - | - | - | - | Furnace | - |
| 48 | **Bookshelf** | 48 | 64 | None | - | - | - | - | Bookshelf | - |
| 49 | **Wooden Door** | 49 | 64 | None | - | - | - | - | Wooden Door | - |
| 50 | **Wooden Slab** | 50 | 64 | None | - | - | - | - | Wooden Slab | - |
| 51 | **Stone Slab** | 51 | 64 | None | - | - | - | - | Stone Slab | - |
| 52 | **Coal** | 52 | 64 | None | - | - | - | - | - | 40s |
| 53 | **Iron Ingot** | 53 | 64 | None | - | - | - | - | - | - |
| 54 | **Gold Ingot** | 54 | 64 | None | - | - | - | - | - | - |
| 55 | **Diamond** | 55 | 64 | None | - | - | - | - | - | - |
| 56 | **Copper Ingot** | 56 | 64 | None | - | - | - | - | - | - |
| 57 | **Apple** | 57 | 64 | None | - | - | 4 / 2.4 | - | - | - |
| 58 | **Leather** | 58 | 64 | None | - | - | - | - | - | - |
| 59 | **Raw Mutton** | 59 | 64 | None | - | - | 3 / 1.8 | - | - | - |
| 60 | **Cooked Mutton** | 60 | 64 | None | - | - | 7 / 9.6 | - | - | - |
| 61 | **Granite** | 61 | 64 | None | - | - | - | - | Granite | - |
| 62 | **Diorite** | 62 | 64 | None | - | - | - | - | Diorite | - |
| 63 | **Andesite** | 63 | 64 | None | - | - | - | - | Andesite | - |
| 64 | **Mossy Cobblestone** | 64 | 64 | None | - | - | - | - | Mossy Cobblestone | - |
| 65 | **Mossy Stone Bricks** | 65 | 64 | None | - | - | - | - | Mossy Stone Bricks | - |
| 66 | **Ice** | 66 | 64 | None | - | - | - | - | Ice | - |
| 67 | **Mud** | 67 | 64 | None | - | - | - | - | Mud | - |
| 68 | **Tall Grass** | 68 | 64 | None | - | - | - | - | Tall Grass | - |
| 69 | **Red Flower** | 69 | 64 | None | - | - | - | - | Red Flower | - |
| 70 | **Yellow Flower** | 70 | 64 | None | - | - | - | - | Yellow Flower | - |
| 71 | **Ladder** | 71 | 64 | None | - | - | - | - | Ladder | - |
| 72 | **Chest** | 72 | 64 | None | - | - | - | - | Chest | - |
| 73 | **Gold Pickaxe** | 73 | 1 | Pickaxe | 1 | 33 | - | 3.75 (0.58s) | - | - |
| 74 | **Gold Axe** | 74 | 1 | Axe | 1 | 33 | - | 6 (0.85s) | - | - |
| 75 | **Gold Shovel** | 75 | 1 | Shovel | 1 | 33 | - | 3 (0.48s) | - | - |
| 76 | **Diamond Pickaxe** | 76 | 1 | Pickaxe | 4 | 1561 | - | 7.5 (0.58s) | - | - |
| 77 | **Diamond Axe** | 77 | 1 | Axe | 4 | 1561 | - | 12 (0.85s) | - | - |
| 78 | **Diamond Shovel** | 78 | 1 | Shovel | 4 | 1561 | - | 6 (0.48s) | - | - |
| 79 | **Wood Sword** | 79 | 1 | Sword | 1 | 60 | - | 4 (0.625s) | - | - |
| 80 | **Stone Sword** | 80 | 1 | Sword | 2 | 132 | - | 5 (0.625s) | - | - |
| 81 | **Iron Sword** | 81 | 1 | Sword | 3 | 251 | - | 6 (0.625s) | - | - |
| 82 | **Gold Sword** | 82 | 1 | Sword | 1 | 33 | - | 4 (0.625s) | - | - |
| 83 | **Diamond Sword** | 83 | 1 | Sword | 4 | 1561 | - | 7 (0.625s) | - | - |
| 84 | **Paper** | 84 | 64 | None | - | - | - | - | - | - |
| 85 | **Book** | 85 | 64 | None | - | - | - | - | - | - |
| 86 | **Clay Ball** | 86 | 64 | None | - | - | - | - | - | - |
| 87 | **Brick** | 87 | 64 | None | - | - | - | - | - | - |
| 88 | **Snowball** | 88 | 64 | None | - | - | - | - | - | - |
| 89 | **Charcoal** | 89 | 64 | None | - | - | - | - | - | 40s |
| 90 | **Sugar Cane** | 90 | 64 | None | - | - | - | - | Sugar Cane | - |
| 91 | **Vine** | 91 | 64 | None | - | - | - | - | Vine | - |
| 92 | **Coal Block** | 92 | 64 | None | - | - | - | - | Coal Block | 400s |
| 93 | **Iron Block** | 93 | 64 | None | - | - | - | - | Iron Block | - |
| 94 | **Gold Block** | 94 | 64 | None | - | - | - | - | Gold Block | - |
| 95 | **Copper Block** | 95 | 64 | None | - | - | - | - | Copper Block | - |
| 96 | **Diamond Block** | 96 | 64 | None | - | - | - | - | Diamond Block | - |
| 97 | **Hay Bale** | 97 | 64 | None | - | - | - | - | Hay Bale | - |
| 98 | **Sandstone** | 98 | 64 | None | - | - | - | - | Sandstone | - |
| 99 | **Polished Granite** | 99 | 64 | None | - | - | - | - | Polished Granite | - |
| 100 | **Polished Diorite** | 100 | 64 | None | - | - | - | - | Polished Diorite | - |
| 101 | **Polished Andesite** | 101 | 64 | None | - | - | - | - | Polished Andesite | - |
| 102 | **Lightning Rod** | 102 | 64 | None | - | - | - | - | Lightning Rod | - |
| 103 | **Spruce Log** | 103 | 64 | None | - | - | - | - | Spruce Log | 6s |
| 104 | **Spruce Planks** | 104 | 64 | None | - | - | - | - | Spruce Planks | 6s |
| 105 | **Spruce Leaves** | 105 | 64 | None | - | - | - | - | Spruce Leaves | - |
| 106 | **Jungle Log** | 106 | 64 | None | - | - | - | - | Jungle Log | 6s |
| 107 | **Jungle Planks** | 107 | 64 | None | - | - | - | - | Jungle Planks | 6s |
| 108 | **Jungle Leaves** | 108 | 64 | None | - | - | - | - | Jungle Leaves | - |
| 109 | **Acacia Log** | 109 | 64 | None | - | - | - | - | Acacia Log | 6s |
| 110 | **Acacia Planks** | 110 | 64 | None | - | - | - | - | Acacia Planks | 6s |
| 111 | **Acacia Leaves** | 111 | 64 | None | - | - | - | - | Acacia Leaves | - |
| 112 | **Dark Oak Log** | 112 | 64 | None | - | - | - | - | Dark Oak Log | 6s |
| 113 | **Dark Oak Planks** | 113 | 64 | None | - | - | - | - | Dark Oak Planks | 6s |
| 114 | **Dark Oak Leaves** | 114 | 64 | None | - | - | - | - | Dark Oak Leaves | - |
| 115 | **Podzol** | 115 | 64 | None | - | - | - | - | Podzol | - |
| 116 | **Mycelium** | 116 | 64 | None | - | - | - | - | Mycelium | - |
| 117 | **Coarse Dirt** | 117 | 64 | None | - | - | - | - | Coarse Dirt | - |
| 118 | **Packed Ice** | 118 | 64 | None | - | - | - | - | Packed Ice | - |
| 119 | **Blue Ice** | 119 | 64 | None | - | - | - | - | Blue Ice | - |
| 120 | **Terracotta** | 120 | 64 | None | - | - | - | - | Terracotta | - |
| 121 | **Terracotta Red** | 121 | 64 | None | - | - | - | - | Terracotta Red | - |
| 122 | **Terracotta Orange** | 122 | 64 | None | - | - | - | - | Terracotta Orange | - |
| 123 | **Terracotta Yellow** | 123 | 64 | None | - | - | - | - | Terracotta Yellow | - |
| 124 | **Terracotta White** | 124 | 64 | None | - | - | - | - | Terracotta White | - |
| 125 | **Terracotta Brown** | 125 | 64 | None | - | - | - | - | Terracotta Brown | - |
| 126 | **Bamboo** | 126 | 64 | None | - | - | - | - | Bamboo | - |
| 127 | **Fern** | 127 | 64 | None | - | - | - | - | Fern | - |
| 128 | **Dead Bush** | 128 | 64 | None | - | - | - | - | Dead Bush | - |
| 129 | **Lily Pad** | 129 | 64 | None | - | - | - | - | Lily Pad | - |
| 130 | **Red Mushroom** | 130 | 64 | None | - | - | - | - | Red Mushroom | - |
| 131 | **Brown Mushroom** | 131 | 64 | None | - | - | - | - | Brown Mushroom | - |
| 132 | **Mushroom Stem** | 132 | 64 | None | - | - | - | - | Mushroom Stem | - |
| 133 | **Red Mushroom Block** | 133 | 64 | None | - | - | - | - | Red Mushroom Block | - |
| 134 | **Brown Mushroom Block** | 134 | 64 | None | - | - | - | - | Brown Mushroom Block | - |
| 135 | **Deepslate** | 135 | 64 | None | - | - | - | - | Deepslate | - |
| 136 | **Deepslate Coal Ore** | 136 | 64 | None | - | - | - | - | Deepslate Coal Ore | - |
| 137 | **Deepslate Iron Ore** | 137 | 64 | None | - | - | - | - | Deepslate Iron Ore | - |
| 138 | **Deepslate Copper Ore** | 138 | 64 | None | - | - | - | - | Deepslate Copper Ore | - |
| 139 | **Deepslate Gold Ore** | 139 | 64 | None | - | - | - | - | Deepslate Gold Ore | - |
| 140 | **Deepslate Diamond Ore** | 140 | 64 | None | - | - | - | - | Deepslate Diamond Ore | - |
| 141 | **Bedrock** | 141 | 64 | None | - | - | - | - | Bedrock | - |
| 142 | **Lava** | 142 | 64 | None | - | - | - | - | Lava | - |
| 143 | **Cobweb** | 143 | 64 | None | - | - | - | - | Cobweb | - |
| 144 | **Cracked Stone Bricks** | 144 | 64 | None | - | - | - | - | Cracked Stone Bricks | - |
| 145 | **Surveyor Token** | 145 | 16 | None | - | - | - | - | - | - |
| 146 | **Cavern Shard** | 146 | 16 | None | - | - | - | - | - | - |
| 147 | **Ancient Seal** | 147 | 16 | None | - | - | - | - | - | - |
| 148 | **Leather Helmet** | 148 | 1 | None | - | 55 | - | - | - | - |
| 149 | **Leather Chestplate** | 149 | 1 | None | - | 80 | - | - | - | - |
| 150 | **Leather Leggings** | 150 | 1 | None | - | 75 | - | - | - | - |
| 151 | **Leather Boots** | 151 | 1 | None | - | 65 | - | - | - | - |
| 152 | **Gold Helmet** | 152 | 1 | None | - | 77 | - | - | - | - |
| 153 | **Gold Chestplate** | 153 | 1 | None | - | 112 | - | - | - | - |
| 154 | **Gold Leggings** | 154 | 1 | None | - | 105 | - | - | - | - |
| 155 | **Gold Boots** | 155 | 1 | None | - | 91 | - | - | - | - |
| 156 | **Iron Helmet** | 156 | 1 | None | - | 165 | - | - | - | - |
| 157 | **Iron Chestplate** | 157 | 1 | None | - | 240 | - | - | - | - |
| 158 | **Iron Leggings** | 158 | 1 | None | - | 225 | - | - | - | - |
| 159 | **Iron Boots** | 159 | 1 | None | - | 195 | - | - | - | - |
| 160 | **Diamond Helmet** | 160 | 1 | None | - | 363 | - | - | - | - |
| 161 | **Diamond Chestplate** | 161 | 1 | None | - | 528 | - | - | - | - |
| 162 | **Diamond Leggings** | 162 | 1 | None | - | 495 | - | - | - | - |
| 163 | **Diamond Boots** | 163 | 1 | None | - | 429 | - | - | - | - |
| 164 | **Shield** | 164 | 1 | None | - | 336 | - | - | - | - |
| 165 | **Oak Boat** | 165 | 1 | None | - | - | - | - | - | - |
| 166 | **Birch Boat** | 166 | 1 | None | - | - | - | - | - | - |
| 167 | **Spruce Boat** | 167 | 1 | None | - | - | - | - | - | - |
| 168 | **Jungle Boat** | 168 | 1 | None | - | - | - | - | - | - |
| 169 | **Acacia Boat** | 169 | 1 | None | - | - | - | - | - | - |
| 170 | **Dark Oak Boat** | 170 | 1 | None | - | - | - | - | - | - |
| 171 | **Empty Map** | 171 | 1 | None | - | - | - | - | - | - |
| 172 | **Filled Map** | 172 | 1 | None | - | - | - | - | - | - |
| 173 | **Compass** | 173 | 64 | None | - | - | - | - | - | - |
| 174 | **Carrot** | 174 | 64 | None | - | - | 3 / 3.6 | - | - | - |
| 175 | **Potato** | 175 | 64 | None | - | - | 1 / 0.6 | - | - | - |
| 176 | **Baked Potato** | 176 | 64 | None | - | - | 5 / 6 | - | - | - |
| 177 | **Beetroot** | 177 | 64 | None | - | - | 1 / 1.2 | - | - | - |
| 178 | **Beetroot Seeds** | 178 | 64 | None | - | - | - | - | - | - |
| 179 | **Pumpkin Seeds** | 179 | 64 | None | - | - | - | - | - | - |
| 180 | **Pumpkin** | 180 | 64 | None | - | - | - | - | Pumpkin | - |
| 181 | **Melon Seeds** | 181 | 64 | None | - | - | - | - | - | - |
| 182 | **Melon** | 182 | 64 | None | - | - | - | - | Melon | - |
| 183 | **Melon Slice** | 183 | 64 | None | - | - | 2 / 1.2 | - | - | - |
| 184 | **Sweet Berries** | 184 | 64 | None | - | - | 2 / 1 | - | - | - |
| 185 | **Wood Hoe** | 185 | 1 | Hoe | 1 | 60 | - | - | - | - |
| 186 | **Stone Hoe** | 186 | 1 | Hoe | 2 | 132 | - | - | - | - |
| 187 | **Iron Hoe** | 187 | 1 | Hoe | 3 | 251 | - | - | - | - |
| 188 | **Gold Hoe** | 188 | 1 | Hoe | 4 | 33 | - | - | - | - |
| 189 | **Diamond Hoe** | 189 | 1 | Hoe | 5 | 1561 | - | - | - | - |
| 190 | **Bone Meal** | 190 | 64 | None | - | - | - | - | - | - |
| 191 | **Composter** | 191 | 64 | None | - | - | - | - | Composter | - |
| 192 | **Shears** | 192 | 1 | Shears | - | 238 | - | - | - | - |
| 193 | **Bucket** | 193 | 16 | None | - | - | - | - | - | - |
| 194 | **Milk Bucket** | 194 | 1 | None | - | - | 2 / 0 | - | - | - |
| 195 | **Egg** | 195 | 64 | None | - | - | - | - | - | - |
| 196 | **Raw Chicken** | 196 | 64 | None | - | - | 2 / 1.2 | - | - | - |
| 197 | **Cooked Chicken** | 197 | 64 | None | - | - | 6 / 7.2 | - | - | - |
| 198 | **Feather** | 198 | 64 | None | - | - | - | - | - | - |
| 199 | **Bowl** | 199 | 64 | None | - | - | - | - | - | - |
| 200 | **Sugar** | 200 | 64 | None | - | - | - | - | - | - |
| 201 | **Beetroot Soup** | 201 | 1 | None | - | - | 6 / 7.2 | - | - | - |
| 202 | **Mushroom Stew** | 202 | 1 | None | - | - | 6 / 7.2 | - | - | - |
| 203 | **Pumpkin Pie** | 203 | 64 | None | - | - | 8 / 4.8 | - | - | - |
| 204 | **Cookie** | 204 | 64 | None | - | - | 2 / 0.4 | - | - | - |
| 205 | **Vegetable Stew** | 205 | 1 | None | - | - | 8 / 10 | - | - | - |
| 206 | **Oak Stairs** | 206 | 64 | None | - | - | - | - | Oak Stairs | - |
| 207 | **Oak Slab** | 207 | 64 | None | - | - | - | - | Oak Slab | - |
| 208 | **Oak Fence** | 208 | 64 | None | - | - | - | - | Oak Fence | - |
| 209 | **Oak Fence Gate** | 209 | 64 | None | - | - | - | - | Oak Fence Gate | - |
| 210 | **Oak Trapdoor** | 210 | 64 | None | - | - | - | - | Oak Trapdoor | - |
| 211 | **Oak Door** | 211 | 64 | None | - | - | - | - | Oak Door | - |
| 212 | **Oak Stripped Log** | 212 | 64 | None | - | - | - | - | Oak Stripped Log | - |
| 213 | **Oak Button** | 213 | 64 | None | - | - | - | - | Oak Button | - |
| 214 | **Oak Pressure Plate** | 214 | 64 | None | - | - | - | - | Oak Pressure Plate | - |
| 215 | **Oak Table** | 215 | 64 | None | - | - | - | - | Oak Table | - |
| 216 | **Oak Chair** | 216 | 64 | None | - | - | - | - | Oak Chair | - |
| 217 | **Oak Bench** | 217 | 64 | None | - | - | - | - | Oak Bench | - |
| 218 | **Oak Sign** | 218 | 64 | None | - | - | - | - | Oak Sign | - |
| 219 | **Oak Shelf** | 219 | 64 | None | - | - | - | - | Oak Shelf | - |
| 220 | **Birch Stairs** | 220 | 64 | None | - | - | - | - | Birch Stairs | - |
| 221 | **Birch Slab** | 221 | 64 | None | - | - | - | - | Birch Slab | - |
| 222 | **Birch Fence** | 222 | 64 | None | - | - | - | - | Birch Fence | - |
| 223 | **Birch Fence Gate** | 223 | 64 | None | - | - | - | - | Birch Fence Gate | - |
| 224 | **Birch Trapdoor** | 224 | 64 | None | - | - | - | - | Birch Trapdoor | - |
| 225 | **Birch Door** | 225 | 64 | None | - | - | - | - | Birch Door | - |
| 226 | **Birch Stripped Log** | 226 | 64 | None | - | - | - | - | Birch Stripped Log | - |
| 227 | **Birch Button** | 227 | 64 | None | - | - | - | - | Birch Button | - |
| 228 | **Birch Pressure Plate** | 228 | 64 | None | - | - | - | - | Birch Pressure Plate | - |
| 229 | **Birch Table** | 229 | 64 | None | - | - | - | - | Birch Table | - |
| 230 | **Birch Chair** | 230 | 64 | None | - | - | - | - | Birch Chair | - |
| 231 | **Birch Bench** | 231 | 64 | None | - | - | - | - | Birch Bench | - |
| 232 | **Birch Sign** | 232 | 64 | None | - | - | - | - | Birch Sign | - |
| 233 | **Birch Shelf** | 233 | 64 | None | - | - | - | - | Birch Shelf | - |
| 234 | **Spruce Stairs** | 234 | 64 | None | - | - | - | - | Spruce Stairs | - |
| 235 | **Spruce Slab** | 235 | 64 | None | - | - | - | - | Spruce Slab | - |
| 236 | **Spruce Fence** | 236 | 64 | None | - | - | - | - | Spruce Fence | - |
| 237 | **Spruce Fence Gate** | 237 | 64 | None | - | - | - | - | Spruce Fence Gate | - |
| 238 | **Spruce Trapdoor** | 238 | 64 | None | - | - | - | - | Spruce Trapdoor | - |
| 239 | **Spruce Door** | 239 | 64 | None | - | - | - | - | Spruce Door | - |
| 240 | **Spruce Stripped Log** | 240 | 64 | None | - | - | - | - | Spruce Stripped Log | - |
| 241 | **Spruce Button** | 241 | 64 | None | - | - | - | - | Spruce Button | - |
| 242 | **Spruce Pressure Plate** | 242 | 64 | None | - | - | - | - | Spruce Pressure Plate | - |
| 243 | **Spruce Table** | 243 | 64 | None | - | - | - | - | Spruce Table | - |
| 244 | **Spruce Chair** | 244 | 64 | None | - | - | - | - | Spruce Chair | - |
| 245 | **Spruce Bench** | 245 | 64 | None | - | - | - | - | Spruce Bench | - |
| 246 | **Spruce Sign** | 246 | 64 | None | - | - | - | - | Spruce Sign | - |
| 247 | **Spruce Shelf** | 247 | 64 | None | - | - | - | - | Spruce Shelf | - |
| 248 | **Jungle Stairs** | 248 | 64 | None | - | - | - | - | Jungle Stairs | - |
| 249 | **Jungle Slab** | 249 | 64 | None | - | - | - | - | Jungle Slab | - |
| 250 | **Jungle Fence** | 250 | 64 | None | - | - | - | - | Jungle Fence | - |
| 251 | **Jungle Fence Gate** | 251 | 64 | None | - | - | - | - | Jungle Fence Gate | - |
| 252 | **Jungle Trapdoor** | 252 | 64 | None | - | - | - | - | Jungle Trapdoor | - |
| 253 | **Jungle Door** | 253 | 64 | None | - | - | - | - | Jungle Door | - |
| 254 | **Jungle Stripped Log** | 254 | 64 | None | - | - | - | - | Jungle Stripped Log | - |
| 255 | **Jungle Button** | 255 | 64 | None | - | - | - | - | Jungle Button | - |
| 256 | **Jungle Pressure Plate** | 256 | 64 | None | - | - | - | - | Jungle Pressure Plate | - |
| 257 | **Jungle Table** | 257 | 64 | None | - | - | - | - | Jungle Table | - |
| 258 | **Jungle Chair** | 258 | 64 | None | - | - | - | - | Jungle Chair | - |
| 259 | **Jungle Bench** | 259 | 64 | None | - | - | - | - | Jungle Bench | - |
| 260 | **Jungle Sign** | 260 | 64 | None | - | - | - | - | Jungle Sign | - |
| 261 | **Jungle Shelf** | 261 | 64 | None | - | - | - | - | Jungle Shelf | - |
| 262 | **Acacia Stairs** | 262 | 64 | None | - | - | - | - | Acacia Stairs | - |
| 263 | **Acacia Slab** | 263 | 64 | None | - | - | - | - | Acacia Slab | - |
| 264 | **Acacia Fence** | 264 | 64 | None | - | - | - | - | Acacia Fence | - |
| 265 | **Acacia Fence Gate** | 265 | 64 | None | - | - | - | - | Acacia Fence Gate | - |
| 266 | **Acacia Trapdoor** | 266 | 64 | None | - | - | - | - | Acacia Trapdoor | - |
| 267 | **Acacia Door** | 267 | 64 | None | - | - | - | - | Acacia Door | - |
| 268 | **Acacia Stripped Log** | 268 | 64 | None | - | - | - | - | Acacia Stripped Log | - |
| 269 | **Acacia Button** | 269 | 64 | None | - | - | - | - | Acacia Button | - |
| 270 | **Acacia Pressure Plate** | 270 | 64 | None | - | - | - | - | Acacia Pressure Plate | - |
| 271 | **Acacia Table** | 271 | 64 | None | - | - | - | - | Acacia Table | - |
| 272 | **Acacia Chair** | 272 | 64 | None | - | - | - | - | Acacia Chair | - |
| 273 | **Acacia Bench** | 273 | 64 | None | - | - | - | - | Acacia Bench | - |
| 274 | **Acacia Sign** | 274 | 64 | None | - | - | - | - | Acacia Sign | - |
| 275 | **Acacia Shelf** | 275 | 64 | None | - | - | - | - | Acacia Shelf | - |
| 276 | **Dark Oak Stairs** | 276 | 64 | None | - | - | - | - | Dark Oak Stairs | - |
| 277 | **Dark Oak Slab** | 277 | 64 | None | - | - | - | - | Dark Oak Slab | - |
| 278 | **Dark Oak Fence** | 278 | 64 | None | - | - | - | - | Dark Oak Fence | - |
| 279 | **Dark Oak Fence Gate** | 279 | 64 | None | - | - | - | - | Dark Oak Fence Gate | - |
| 280 | **Dark Oak Trapdoor** | 280 | 64 | None | - | - | - | - | Dark Oak Trapdoor | - |
| 281 | **Dark Oak Door** | 281 | 64 | None | - | - | - | - | Dark Oak Door | - |
| 282 | **Dark Oak Stripped Log** | 282 | 64 | None | - | - | - | - | Dark Oak Stripped Log | - |
| 283 | **Dark Oak Button** | 283 | 64 | None | - | - | - | - | Dark Oak Button | - |
| 284 | **Dark Oak Pressure Plate** | 284 | 64 | None | - | - | - | - | Dark Oak Pressure Plate | - |
| 285 | **Dark Oak Table** | 285 | 64 | None | - | - | - | - | Dark Oak Table | - |
| 286 | **Dark Oak Chair** | 286 | 64 | None | - | - | - | - | Dark Oak Chair | - |
| 287 | **Dark Oak Bench** | 287 | 64 | None | - | - | - | - | Dark Oak Bench | - |
| 288 | **Dark Oak Sign** | 288 | 64 | None | - | - | - | - | Dark Oak Sign | - |
| 289 | **Dark Oak Shelf** | 289 | 64 | None | - | - | - | - | Dark Oak Shelf | - |
| 290 | **Cobblestone Stairs** | 290 | 64 | None | - | - | - | - | Cobblestone Stairs | - |
| 291 | **Cobblestone Slab** | 291 | 64 | None | - | - | - | - | Cobblestone Slab | - |
| 292 | **Cobblestone Wall** | 292 | 64 | None | - | - | - | - | Cobblestone Wall | - |
| 293 | **Stone Stairs** | 293 | 64 | None | - | - | - | - | Stone Stairs | - |
| 294 | **Stone Cut Slab** | 294 | 64 | None | - | - | - | - | Stone Cut Slab | - |
| 295 | **Stone Wall** | 295 | 64 | None | - | - | - | - | Stone Wall | - |
| 296 | **Stone Bricks Stairs** | 296 | 64 | None | - | - | - | - | Stone Bricks Stairs | - |
| 297 | **Stone Bricks Slab** | 297 | 64 | None | - | - | - | - | Stone Bricks Slab | - |
| 298 | **Stone Bricks Wall** | 298 | 64 | None | - | - | - | - | Stone Bricks Wall | - |
| 299 | **Mossy Cobblestone Stairs** | 299 | 64 | None | - | - | - | - | Mossy Cobblestone Stairs | - |
| 300 | **Mossy Cobblestone Slab** | 300 | 64 | None | - | - | - | - | Mossy Cobblestone Slab | - |
| 301 | **Mossy Cobblestone Wall** | 301 | 64 | None | - | - | - | - | Mossy Cobblestone Wall | - |
| 302 | **Mossy Stone Bricks Stairs** | 302 | 64 | None | - | - | - | - | Mossy Stone Bricks Stairs | - |
| 303 | **Mossy Stone Bricks Slab** | 303 | 64 | None | - | - | - | - | Mossy Stone Bricks Slab | - |
| 304 | **Mossy Stone Bricks Wall** | 304 | 64 | None | - | - | - | - | Mossy Stone Bricks Wall | - |
| 305 | **Bricks Stairs** | 305 | 64 | None | - | - | - | - | Bricks Stairs | - |
| 306 | **Bricks Slab** | 306 | 64 | None | - | - | - | - | Bricks Slab | - |
| 307 | **Bricks Wall** | 307 | 64 | None | - | - | - | - | Bricks Wall | - |
| 308 | **Sandstone Stairs** | 308 | 64 | None | - | - | - | - | Sandstone Stairs | - |
| 309 | **Sandstone Slab** | 309 | 64 | None | - | - | - | - | Sandstone Slab | - |
| 310 | **Sandstone Wall** | 310 | 64 | None | - | - | - | - | Sandstone Wall | - |
| 311 | **Deepslate Stairs** | 311 | 64 | None | - | - | - | - | Deepslate Stairs | - |
| 312 | **Deepslate Slab** | 312 | 64 | None | - | - | - | - | Deepslate Slab | - |
| 313 | **Deepslate Wall** | 313 | 64 | None | - | - | - | - | Deepslate Wall | - |
| 314 | **Polished Granite Stairs** | 314 | 64 | None | - | - | - | - | Polished Granite Stairs | - |
| 315 | **Polished Granite Slab** | 315 | 64 | None | - | - | - | - | Polished Granite Slab | - |
| 316 | **Polished Granite Wall** | 316 | 64 | None | - | - | - | - | Polished Granite Wall | - |
| 317 | **Polished Diorite Stairs** | 317 | 64 | None | - | - | - | - | Polished Diorite Stairs | - |
| 318 | **Polished Diorite Slab** | 318 | 64 | None | - | - | - | - | Polished Diorite Slab | - |
| 319 | **Polished Diorite Wall** | 319 | 64 | None | - | - | - | - | Polished Diorite Wall | - |
| 320 | **Polished Andesite Stairs** | 320 | 64 | None | - | - | - | - | Polished Andesite Stairs | - |
| 321 | **Polished Andesite Slab** | 321 | 64 | None | - | - | - | - | Polished Andesite Slab | - |
| 322 | **Polished Andesite Wall** | 322 | 64 | None | - | - | - | - | Polished Andesite Wall | - |
| 323 | **Chiseled Stone Bricks** | 323 | 64 | None | - | - | - | - | Chiseled Stone Bricks | - |
| 324 | **Smooth Stone** | 324 | 64 | None | - | - | - | - | Smooth Stone | - |
| 325 | **Smooth Sandstone** | 325 | 64 | None | - | - | - | - | Smooth Sandstone | - |
| 326 | **Cut Sandstone** | 326 | 64 | None | - | - | - | - | Cut Sandstone | - |
| 327 | **Polished Deepslate** | 327 | 64 | None | - | - | - | - | Polished Deepslate | - |
| 328 | **Deepslate Bricks** | 328 | 64 | None | - | - | - | - | Deepslate Bricks | - |
| 329 | **Cracked Deepslate Bricks** | 329 | 64 | None | - | - | - | - | Cracked Deepslate Bricks | - |
| 330 | **Roof Shingles** | 330 | 64 | None | - | - | - | - | Roof Shingles | - |
| 331 | **Glass Pane** | 331 | 64 | None | - | - | - | - | Glass Pane | - |
| 332 | **Rose Glass Pane** | 332 | 64 | None | - | - | - | - | Rose Glass Pane | - |
| 333 | **Amber Glass Pane** | 333 | 64 | None | - | - | - | - | Amber Glass Pane | - |
| 334 | **Smoked Glass Pane** | 334 | 64 | None | - | - | - | - | Smoked Glass Pane | - |
| 335 | **Lantern** | 335 | 64 | None | - | - | - | - | Lantern | - |
| 336 | **Chain** | 336 | 64 | None | - | - | - | - | Chain | - |
| 337 | **Candle** | 337 | 64 | None | - | - | - | - | Candle | - |
| 338 | **Campfire** | 338 | 64 | None | - | - | - | - | Campfire | - |
| 339 | **Bed** | 339 | 64 | None | - | - | - | - | Bed | - |
| 340 | **Barrel** | 340 | 64 | None | - | - | - | - | Barrel | - |
| 341 | **Painting** | 341 | 64 | None | - | - | - | - | Painting | - |
| 342 | **Item Frame** | 342 | 64 | None | - | - | - | - | Item Frame | - |
| 343 | **Flower Pot** | 343 | 64 | None | - | - | - | - | Flower Pot | - |
| 344 | **Carpet** | 344 | 64 | None | - | - | - | - | Carpet | - |
| 345 | **Dirt Path** | 345 | 64 | None | - | - | - | - | Dirt Path | - |
| 346 | **Stone Paving** | 346 | 64 | None | - | - | - | - | Stone Paving | - |
| 347 | **Scaffold** | 347 | 64 | None | - | - | - | - | Scaffold | - |
| 348 | **Power Wire** | 348 | 64 | None | - | - | - | - | Power Wire | - |
| 349 | **Lever** | 349 | 64 | None | - | - | - | - | Lever | - |
| 350 | **Repeater** | 350 | 64 | None | - | - | - | - | Repeater | - |
| 351 | **AND Gate** | 351 | 64 | None | - | - | - | - | AND Gate | - |
| 352 | **OR Gate** | 352 | 64 | None | - | - | - | - | OR Gate | - |
| 353 | **NOT Gate** | 353 | 64 | None | - | - | - | - | NOT Gate | - |
| 354 | **Powered Lamp** | 354 | 64 | None | - | - | - | - | Powered Lamp | - |
| 355 | **Hopper** | 355 | 64 | None | - | - | - | - | Hopper | - |
| 356 | **Piston** | 356 | 64 | None | - | - | - | - | Piston | - |
| 357 | **Sticky Piston** | 357 | 64 | None | - | - | - | - | Sticky Piston | - |
| 358 | **Daylight Sensor** | 358 | 64 | None | - | - | - | - | Daylight Sensor | - |
| 359 | **Observer** | 359 | 64 | None | - | - | - | - | Observer | - |
| 360 | **Crop Sensor** | 360 | 64 | None | - | - | - | - | Crop Sensor | - |
| 361 | **Automatic Harvester** | 361 | 64 | None | - | - | - | - | Automatic Harvester | - |
| 362 | **Surveyor Compass** | 362 | 1 | None | - | 96 | - | - | - | - |
| 363 | **Echo Lantern** | 363 | 1 | None | - | 64 | - | - | - | - |
| 364 | **Ancient Explorer Tool** | 364 | 1 | Pickaxe | 3 | 1024 | - | 5 (0.58s) | - | - |
| 365 | **Resonant Core** | 365 | 16 | None | - | - | - | - | - | - |

## Key Item Categories

* **Building Materials**: Wood families (Oak, Birch, Spruce, Jungle, Acacia, Dark Oak), Stone varieties (Cobblestone, Stone Bricks, Mossy, Cracked, Chiseled), Deepslate variants, Terracotta, Glass, Sandstone.
* **Tools & Combat**: Pickaxes, Axes, Shovels, Swords, Hoes across 5 standard tiers plus the Ancient Explorer Tool; Leather, Gold, Iron, and Diamond armor sets; Shield.
* **Agriculture & Nutrition**: Seeds, Wheat, Bread, Meats, Stews, Pies, Berries, Milk, Composter, Shears.
* **Automation & Redstone**: Power Wire, Lever, Buttons, Pressure Plates, Repeater, Logic Gates (AND, OR, NOT), Power Lamp, Hopper, Pistons, Sensors, Auto-Harvester.
* **Transportation & Navigation**: 6 Boat varieties, Compass, Empty Map, Filled Map, Waypoints.
* **Exploration & Relics**: Surveyor Token, Cavern Shard, Ancient Seal, Surveyor Compass, Echo Lantern, Resonant Core.

## Related Pages

- [Crafting Guide](Crafting)
- [Smelting & Fuel](Smelting)
- [Tools & Equipment](Tools-and-Equipment)

← [Village Requests and Projects](Village-Requests-and-Projects) • [Wiki Home](Home) • [Crafting](Crafting) →



## Sources and scope

[src/Definitions.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Definitions.cpp) · [src/Survival.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Survival.cpp) · [src/Farming.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Farming.cpp) · [src/Equipment.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Equipment.cpp) · [src/Player.cpp](https://github.com/BocchiTheTank131/Codex-Minecraft/blob/48f751131a5a5d430fdbb4ce5b2dcba5a7aee6c1/src/Player.cpp).

Reviewed November 3, 2026 against the local v2.20.1 candidate and published v2.20.0 baseline. Source links pin the published baseline; explicitly labeled candidate changes are not included in that commit.
