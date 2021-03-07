# BetterBackpacksAPI
BetterBackpacksAPI can be used to make some checks easily.
## `com.alonsoaliaga.betterbackpacks.api.BetterBackpacksAPI`
### Available methods
### `ItemStack createBackpack(int tier)`
+ Create backpack with specific tier.
### `ItemStack createBackpack(@Nonnull String texture, int tier)`
+ Create backpack with specific texture and tier.
### `ItemStack createBackpack(@Nonnull String texture, int tier, String displayName)`
+ Create backpack with custom texture, tier and displayname.
### `boolean openUniqueBackpacksGUI(Player player)`
+ Open unique backpacks GUI for player. Returns false if not success.
### `boolean isBackpackItem(@Nonnull ItemStack itemStack)`
+ Check if item is valid backpack.

### Available events
### `BackpackCraftEvent`
+ When player crafts a backpack.
### `BackpackOpenEvent`
+ When player opens backpack.
### `BackpackCloseEvent`
+ When player closes backpack.
### `BackpackTankUseEvent`
+ When player uses backpack tank. Deposits or takes out liquid.