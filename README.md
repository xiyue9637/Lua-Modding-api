本手册提供了在游戏modding中使用Lua时可用的全局函数和对象的详细信息。

## 全局对象

以下对象直接暴露为Lua全局变量，可以直接访问其属性和方法。

### `game`
当前 `Dungeon` 类的实例，提供对游戏核心状态和机制的访问。
**类型:** `userdata` (Java `Dungeon` 类实例)
**示例:**
```lua
print(game.level.depth)
```

### `backpack`
英雄背包的实例，允许检查和操作背包中的物品。
**类型:** `userdata` (Java `Bag` 类实例)
**示例:**
```lua
print("背包物品数量: " .. #astable(backpack.items))
-- 注意：直接操作Java集合可能需要PGet/PSet
```

### `hero`
当前玩家英雄的实例，提供对英雄属性、状态和行为的访问。
**类型:** `userdata` (Java `Hero` 类实例)
**示例:**
```lua
print("英雄生命值: " .. hero.HP)
hero.HP = hero.HP + 10 -- 增加英雄生命值
```

## 全局函数

以下是可在Lua脚本中直接调用的全局函数。

### `print(...)`
将一个或多个值打印到输出控制台。所有参数将转换为字符串并以制表符分隔。
**参数:** `...` (任意数量的值)
**返回:** `nil`
**示例:**
```lua
print("Hello, World!")
print("英雄位置:", hero.pos, "生命值:", hero.HP)
```

### `item(itemClassName)`
生成一个指定类名的随机物品实例。
**参数:**
* `itemClassName` (`string`): 物品的类名（不包含包路径，例如 `"Torch"`）。
**返回:** `userdata` (新生成的物品实例)
**示例:**
```lua
local myTorch = item("Torch")
print("生成了一个物品:", myTorch)
```

### `give(itemClassName, [count], [bypass_stack_limit])`
将一个或多个指定类名的物品添加到英雄的背包。
**参数:**
* `itemClassName` (`string`): 物品的类名（不包含包路径，例如 `"Torch"`）。
* `count` (`number`, 可选, 默认 `1`): 要给予的物品数量。
* `bypass_stack_limit` (`boolean`, 可选, 默认 `false`): 如果为 `true`，则会强制添加多个单独的物品实例，即使它们通常可以堆叠。这会绕过物品堆叠逻辑，例如给予100个单独的火把。如果为`false`，则会尝试堆叠。
**返回:** `userdata` (新生成的物品实例，如果 `bypass_stack_limit` 为 `true` 则返回 `nil`)
**示例:**
```lua
give("Ankh") -- 给予一个复活十字章
give("PotionOfHealing", 3) -- 给予3个治疗药水，会堆叠
give("ScrollOfIdentify", 5, true) -- 给予5个独立的鉴定卷轴实例
```

### `spawn(mobClassName, x, y)`
在指定坐标生成一个怪物。
**参数:**
* `mobClassName` (`string`): 怪物的类名（不包含包路径，例如 `"Rat"`）。
* `x` (`number`): 生成点的X坐标。
* `y` (`number`): 生成点的Y坐标。
**返回:** `userdata` (新生成的怪物实例)
**示例:**
```lua
local rat = spawn("Rat", 5, 5) -- 在(5,5)坐标生成一只老鼠
print("生成了老鼠，生命值:", rat.HP)
```

### `pos()`
获取英雄当前位置的详细信息。
**参数:** 无
**返回:** `table`
* `x` (`number`): 英雄所在单元格的X坐标。
* `y` (`number`): 英雄所在单元格的Y坐标。
* `cell` (`number`): 英雄所在单元格的索引（内部游戏表示）。
**示例:**
```lua
local currentPos = pos()
print("英雄在地图上的X:", currentPos.x, "Y:", currentPos.y, "单元格索引:", currentPos.cell)
```

### `change_map(x, y, newTerrainType)`
修改地图上指定坐标的方块地形。
**参数:**
* `x` (`number`): 要修改的方块的X坐标。
* `y` (`number`): 要修改的方块的Y坐标。
* `newTerrainType` (`number`): 新地形的整数类型ID。这些ID通常对应游戏内部的 `Level.TERRAIN` 常量，例如 `Level.TERRAIN.WALL`、`Level.TERRAIN.DOOR` 等。你需要查阅游戏源码或相关文档来获取具体数值。
**返回:** `nil`
**示例:**
```lua
change_map(5, 5, 8) -- 将 (5,5) 变为门
```
**注意:** `newTerrainType` 的具体数值需要查阅游戏代码，例如 `com.shatteredpixel.shatteredpixeldungeon.levels.Level` 中的 `TERRAIN` 常量。
| 常量名          | 数值 | 描述                                       |
| :-------------- | :--- | :----------------------------------------- |
| `CHASM`         | `0`  | 深渊/裂隙，通常无法通过                    |
| `EMPTY`         | `1`  | 空地/地板，可通行                          |
| `GRASS`         | `2`  | 草地                                       |
| `EMPTY_WELL`    | `3`  | 空井                                       |
| `WALL`          | `4`  | 墙壁，不可通行，阻挡视线                   |
| `DOOR`          | `5`  | 门，可打开或破坏                           |
| `OPEN_DOOR`     | `6`  | 已打开的门                                 |
| `ENTRANCE`      | `7`  | 楼层入口                                   |
| `ENTRANCE_SP`   | `37` | 特殊楼层入口                               |
| `EXIT`          | `8`  | 楼层出口                                   |
| `EMBERS`        | `9`  | 灰烬/余烬                                  |
| `LOCKED_DOOR`   | `10` | 锁着的门，需要钥匙或特定方法打开           |
| `CRYSTAL_DOOR`  | `31` | 水晶门                                     |
| `PEDESTAL`      | `11` | 基座/讲台                                  |
| `WALL_DECO`     | `12` | 墙壁装饰                                   |
| `BARRICADE`     | `13` | 路障，通常可破坏                           |
| `EMPTY_SP`      | `14` | 特殊空地                                   |
| `HIGH_GRASS`    | `15` | 高草丛，通常可以隐藏                      |
| `FURROWED_GRASS`| `30` | 有沟壑的草地                               |
| `SECRET_DOOR`   | `16` | 秘密门，通常需要发现                       |
| `SECRET_TRAP`   | `17` | 秘密陷阱，未激活但可能触发                 |
| `TRAP`          | `18` | 陷阱，已激活或可见的陷阱                   |
| `INACTIVE_TRAP` | `19` | 未激活的陷阱                               |
| `EMPTY_DECO`    | `20` | 空地装饰                                   |
| `LOCKED_EXIT`   | `21` | 锁着的出口                                 |
| `UNLOCKED_EXIT` | `22` | 已解锁的出口                               |
| `WELL`          | `24` | 井，可能提供增益或负面效果                 |
| `BOOKSHELF`     | `27` | 书架                                       |
| `ALCHEMY`       | `28` | 炼金台                                     |
| `CUSTOM_DECO_EMPTY` | `32` | 自定义视觉效果的常规空地，不可覆盖      |
| `CUSTOM_DECO`   | `23` | 隐形装饰，也用于自定义视觉效果 (旧的标志ID) |
| `STATUE`        | `25` | 雕像                                       |
| `STATUE_SP`     | `26` | 特殊雕像                                   |
| `REGION_DECO`   | `33` | 区域装饰                                   |
| `REGION_DECO_ALT` | `34` | 区域装饰的替代视觉效果                     |
| `MINE_CRYSTAL`  | `35` | 矿洞水晶                                   |
| `MINE_BOULDER`  | `36` | 矿洞巨石                                   |
| `WATER`         | `29` | 水                                         |


### `pget(object, field_name, [declare_class_name])`
获取Java对象的指定私有或公共字段的值。
**参数:**
* `object` (`userdata`): 要获取字段的Java对象实例。
* `field_name` (`string`): 要获取的字段的名称。
* `declare_class_name` (`string`, 可选): 声明该字段的Java类的完整包路径。如果字段是私有的且在父类中声明，则可能需要此参数来指定从哪个类开始查找字段。例如，`"com.shatteredpixel.shatteredpixeldungeon.actors.Hero"`。
**返回:** `any` (字段的值，转换为对应的Lua类型)
**示例:**
```lua
local heroHP = pget(hero, "HP") -- 获取英雄的HP字段
print("英雄当前生命值:", heroHP)

-- 获取英雄背包的容量 (可能需要指定声明类，因为它是私有字段)
-- 假设 Bag 类有一个名为 'capacity' 的私有字段
local backpackCapacity = pget(backpack, "capacity", "com.shatteredpixel.shatteredpixeldungeon.items.backpack.Bag")
print("背包容量:", backpackCapacity)
```

### `pset(object, field_name, new_value, [declare_class_name])`
设置Java对象的指定私有或公共字段的值。
**参数:**
* `object` (`userdata`): 要设置字段的Java对象实例。
* `field_name` (`string`): 要设置的字段的名称。
* `new_value` (`any`): 要设置的新值。Lua值会尝试转换为字段期望的Java类型。
* `declare_class_name` (`string`, 可选): 声明该字段的Java类的完整包路径。如果字段是私有的且在父类中声明，则可能需要此参数来指定从哪个类开始查找字段。
**返回:** `nil` (成功时)
**示例:**
```lua
pset(hero, "HP", 100) -- 将英雄的HP设置为100
print("英雄生命值设置为:", pget(hero, "HP"))

-- 假设 Mob 类有一个名为 'speed' 的私有字段，将其修改为2.0
local mob = spawn("Rat", 10, 10)
pset(mob, "speed", 2.0, "com.shatteredpixel.shatteredpixeldungeon.actors.mobs.Mob")
print("老鼠的速度设置为:", pget(mob, "speed", "com.shatteredpixel.shatteredpixeldungeon.actors.mobs.Mob"))
```

### `add_buff(target, buff_name, duration)`
给目标角色添加一个 Buff。
**参数:**
* `target` (`userdata`): 要添加 Buff 的角色实例（例如 `hero` 或 `spawn` 返回的怪物）。
* `buff_name` (`string`): Buff 的类名（不包含包路径，例如 `"Invisibility"`、`"Roots"`）。
* `duration` (`number`): Buff 的持续时间（浮点数）。
**返回:** `nil`
**示例:**
```lua
add_buff(hero, "Invisibility", 5.0) -- 给英雄添加5秒的隐身Buff
local mob = spawn("Crab", 3, 3)
add_buff(mob, "Roots", 3.0) -- 给螃蟹添加3秒的根植Buff
```
**注意:** `buff_name` 的具体类名需要查阅游戏代码，例如 `com.shatteredpixel.shatteredpixeldungeon.actors.buffs` 包下的类。

### `get_mob([options_table])`
获取当前楼层中的怪物。可以根据可选参数筛选和排序。
**参数:**
* `options_table` (`table`, 可选): 一个包含筛选和排序选项的表。
  * `class` (`string`, 可选): 怪物的类名（不包含包路径，例如 `"Goblin"`）。如果提供，将只返回该类型的怪物。
  * `min_dist` (`number`, 可选, 默认 `-1`): 怪物与英雄的最小距离。
  * `max_dist` (`number`, 可选, 默认 `Infinity`): 怪物与英雄的最大距离。
  * `index` (`number`, 可选): 如果提供，将返回筛选并按距离排序后的列表中的特定索引处的怪物（Lua索引从1开始）。
**返回:**
* 如果没有提供 `options_table` 或提供了 `options_table` 但没有 `index` 字段: `table` (所有符合条件的怪物实例列表，按与英雄的距离升序排序)。
* 如果提供了 `index` 字段: `userdata` (指定索引处的怪物实例) 或 `nil` (如果索引越界)。
**示例:**
```lua
-- 获取所有怪物
local allMobs = get_mob()
for i, mob in ipairs(allMobs) do
    print("怪物:", mob, "类型:", pget(mob, "name"), "距离:", hero.distance(mob))
end

-- 获取所有史莱姆 (Slime)
local slimes = get_mob({class = "Slime"})
for i, slime in ipairs(slimes) do
    print("史莱姆:", slime, "距离:", hero.distance(slime))
end

-- 获取距离英雄最近的怪物
local closestMob = get_mob({index = 1})
if closestMob then
    print("最近的怪物:", pget(closestMob, "name"), "距离:", hero.distance(closestMob))
end

-- 获取距离在 5 到 10 格之间的所有老鼠
local ratsInRange = get_mob({class = "Rat", min_dist = 5, max_dist = 10})
for i, rat in ipairs(ratsInRange) do
    print("范围内老鼠:", pget(rat, "name"), "距离:", hero.distance(rat))
end
```
**注意:** `hero.distance(mob)` 是Java对象 `hero` 的一个方法，可以直接在Lua中调用。

### `get_items([itemClassName])`
获取英雄背包中的物品。
**参数:**
* `itemClassName` (`string`, 可选): 物品的类名（不包含包路径，例如 `"Ankh"`）。如果提供，将只返回该类型的物品。
**返回:** `table` (符合条件的物品实例列表)
**示例:**
```lua
-- 获取背包中所有物品
local allItems = get_items()
for i, item in ipairs(allItems) do
    print("物品:", item, "名称:", pget(item, "name"))
end

-- 获取背包中所有治疗药水 (PotionOfHealing)
local healingPotions = get_items("PotionOfHealing")
for i, potion in ipairs(healingPotions) do
    print("治疗药水:", potion, "数量:", pget(potion, "quantity"))
end
```

### `change_level(depth, [branch])`
将玩家传送到指定深度和分支的楼层。
**参数:**
* `depth` (`number`): 目标楼层深度（整数）。
* `branch` (`number`, 可选, 默认 `0`): 目标楼层所在的分支ID。0通常是主地牢分支。其他分支（如下水道、监狱等）有不同的ID，需要查阅游戏内部定义。
**返回:** `nil`
**示例:**
```lua
change_level(1) -- 传送到地牢1层
change_level(15, 0) -- 传送到主地牢的15层
-- change_level(1, 1) -- 假设分支1是下水道，传送到下水道1层 (分支ID需要查阅游戏)
```
**警告:** 立即切换场景，请谨慎使用此函数，因为它会中断当前的游戏流程。

### `help(object)`
提供关于给定Java对象实例的详细信息，包括其类层次结构中的所有字段和方法。
**参数:**
* `object` (`userdata`): 一个Java对象实例，例如 `hero`、`backpack` 或由 `spawn` 返回的怪物。
**返回:** `string` (包含对象信息格式化后的字符串)
**示例:**
```lua
print(help(hero))
-- 这将打印出关于 hero 对象的所有公共/私有字段和方法，包括其父类的。

local rat = spawn("Rat", 1, 1)
print(help(rat))
-- 查看新生成的 Rat 对象的详细信息。
```
**注意:** 此函数通过Java反射获取信息，因此可以显示私有字段和方法（尽管您可能需要 `pget` 和 `pset` 来实际访问或修改它们）。输出可能会非常冗长，因为它会列出类及其所有父类的字段和方法。

### `get_class(className)`
尝试通过类名获取对应的Java `Class` 对象。此函数会尝试拼接多个预定义的包路径前缀，以方便查找游戏内部的类（如物品、怪物、Buff等）。
**参数:**
* `className` (`string`): 要查找的Java类名。可以是完整包路径（如 `"java.lang.String"`），也可以是简短的类名（如 `"Torch"`、`"Rat"`），函数会自动尝试拼接游戏相关的包路径。
**返回:** `userdata` (对应的Java `Class` 对象)
**抛出错误:** 如果无法找到指定的类。
**示例:**
```lua
local heroClass = get_class("Hero")
print("英雄类的名称:", heroClass.name)

local torchClass = get_class("Torch")
print("火把类的简单名称:", torchClass.simpleName)

-- 获取 Java String 类的实例
local stringClass = get_class("java.lang.String")
print("String 类的名称:", stringClass.name)

-- 你可以用它来生成一个物品 (但 item() 函数更方便)
-- local potionOfHealingClass = get_class("PotionOfHealing")
-- local newPotion = Generator.random(potionOfHealingClass) -- 这是一个更底层的操作示例
```
**用途:** 这个函数主要用于需要 `Class` 对象作为参数的更高级的Java互操作操作，例如当你需要通过反射调用某个静态方法，或者需要手动创建 `Generator.random()` 以外的物品实例时（尽管目前 `item()` 函数已经封装了这一功能）。它也适用于在使用 `pget` 或 `pset` 时需要提供 `declare_class_name` 参数，但你不想硬编码完整包路径的情况。

### `tick`
在游戏每一帧执行的lua函数或者函数表，系统会在每个游戏刻识别并调用。
**示例:**
```lua
tick = function()
    hero.HP = 10
    -- 锁血10
end
```

### `turn`
在游戏每个回合执行的lua函数或者函数表，系统会在每个游戏回合识别并调用。
**示例:**
```lua
tick = function()
    if hero.HP < 20 then
        -- 当玩家的血量小于20时自动回血
        hero.HP = hero.HP + 1
    end
end
```