# Bigger Capacity Fixed

基于 BiggerCapacity 开发，进行了一些修复和优化。

与原版 BiggerCapacity 不兼容，安装后请禁用原版mod。

## 注意

配置使用独立路径 `mods/settings/BiggerCapacityFixed/config.json`。

第一次加载本mod时将尝试从原版mod继承各项倍率和数值，调整数值可以在文件路径中进行或在游戏mod配置菜单中进行。

## 更改内容

### 游戏内配置界面

在游戏的模组管理页中，启用 Bigger Capacity Fixed 后，通过模组旁的“选项 / Options”按钮编辑配置。

### 发电机倍率修复

原 mod 放大 `Generator.WattageRating`，却没有放大发电机内部缓冲容量。以 800 W 发电机为例，原版 800 J 缓冲在每次 0.2 秒更新时会截断高倍率发电量，导致`GeneratorMultiplier`虽能调整大小，但实际上最大生效倍率仅为5。

### 变压器倍率修复和分离

从 `WireMultiplier` 分离变压器的控制倍数，并消除原 mod 会意外叠加发电机倍率的bug，现在变压器倍率 `TransformerMultiplier` 可以单独配置了。

### 迷你冰箱和储存砖修复

原 mod 中 迷你冰箱和储存砖走 `OtherMultiplier`，不受冰箱容量或储存倍率控制，现在将它们归类于储存倍率（与普通冰箱相同），并新增了单独的数值设置。

### 导热板修复

原 mod 中 导热板被忽略，现在走管道倍率，并新增数值设置。

### 新增气泵、液泵（包含迷你）调整

能调管道却不能调泵，这显然不合理，所以现在也可以调整泵的容量。

### 放电器无法装入移动电源修复（2026-12-12，v2.0.4）

`OtherMultiplier` 不为 1 时，袖珍放电器和大型放电器的储存容量会被一起缩放。放电器原本正好装一个 20 kg 的复用移动电源，容量小于 20 kg 时游戏不会把移动电源分配给运送任务，导致复制人和自动清扫器都不往放电器里运送。现在两种放电器不再受倍率影响，保持原版容量。

### 其他模组建筑的容量设置被重置修复（2026-12-24，v2.0.5）

`OtherMultiplier` 不为 1 时，带有多个内部储存的模组建筑（例如 Ronivan's Legacy 的高科技冰箱）会在读档后把玩家设置的储存上限重置为很小的数值。现在只有主储存会影响该设置。已经被重置的建筑需要手动重新设置一次。

### 与 Ronivan's Legacy 高压管道的兼容修复（2026-12-24，v2.0.6）

同时使用 Ronivan's Legacy 时，它仍按原版容量判断管道和运输轨道，导致液体管道过压损坏、管桥被限制在 10 kg、运输轨道和运输轨桥掉落物品。现在会把调整后的容量告知该模组。注意：实际容量 = 倍率 × 数值，例如 `PipeMultiplier`=4、`LiquidPipe`=10 时为 40 kg。

这是模组的github地址，如果它对你有帮助，请帮我点亮仓库的star，这对我很有意义

[https://github.com/Marztop/ONI_BiggerCapacity_Fixed](https://github.com/Marztop/ONI_BiggerCapacity_Fixed)

---

# Bigger Capacity Fixed

Based on BiggerCapacity, with fixes and improvements.

Incompatible with the original BiggerCapacity. Please disable the original mod after installing this one.

## Notes

The configuration uses a separate path: `mods/settings/BiggerCapacityFixed/config.json`.

On the first load, this mod will attempt to inherit multipliers and values from the original mod. You can adjust these values in the configuration file at the path above or through the in-game mod configuration menu.

## Changes

### In-game configuration interface

After enabling Bigger Capacity Fixed on the game's Mods screen, use the “选项 / Options” button next to the mod to edit its configuration.

### Generator multiplier fix

The original mod scales `Generator.WattageRating` without scaling the generator's internal buffer capacity. For an 800 W generator, the original 800 J buffer caps high-multiplier power generation during each 0.2-second update. As a result, although `GeneratorMultiplier` can be adjusted, the maximum effective multiplier is only 5.

### Transformer multiplier fix and separation

Transformer scaling has been separated from `WireMultiplier`, and the original mod's bug that unintentionally stacked the generator multiplier has been fixed. The transformer multiplier, `TransformerMultiplier`, can now be configured independently.

### Mini fridge and storage tile fixes

In the original mod, mini fridges and storage tiles used `OtherMultiplier` and were not controlled by the fridge capacity or storage multiplier. They now use the storage multiplier, just like regular fridges, and have their own individual value settings.

### Conduction panel fix

Conduction panels were overlooked in the original mod. They now use the pipe multiplier and have their own value setting.

### New gas and liquid pump adjustments, including mini pumps

Being able to adjust pipes but not pumps clearly makes little sense, so pump capacities can now be adjusted as well.

### Fix: dischargers not accepting power banks (2026-12-12, v2.0.4)

When `OtherMultiplier` was not 1, the storage of the Compact Discharger and Large Discharger was scaled as well. A discharger holds exactly one 20 kg Eco Power Bank; with less than 20 kg of capacity the game never assigns a power bank to the delivery, so neither Duplicants nor Auto-Sweepers would fill it. Both dischargers are now excluded from the multiplier and keep their vanilla capacity.

### Fix: capacity setting reset on some modded buildings (2026-12-24, v2.0.5)

When `OtherMultiplier` was not 1, modded buildings with several internal storages (such as the high-tech fridges from Ronivan's Legacy) had their storage limit reset to a very low value on load. Now only the main storage affects this setting. Buildings that were already reset need their limit set once more.

### Fix: compatibility with Ronivan's Legacy high-pressure pipes (2026-12-24, v2.0.6)

When used with Ronivan's Legacy, that mod still assumed vanilla capacities, so liquid pipes took overpressure damage, pipe bridges were capped at 10 kg, and conveyor rails and bridges dropped items. The adjusted capacities are now shared with it. Note: final capacity = multiplier × value, e.g. `PipeMultiplier`=4 and `LiquidPipe`=10 gives 40 kg.

Here is the mod's GitHub repository. If this mod has helped you, please give the repository a star. It would mean a lot to me.

[https://github.com/Marztop/ONI_BiggerCapacity_Fixed](https://github.com/Marztop/ONI_BiggerCapacity_Fixed)
