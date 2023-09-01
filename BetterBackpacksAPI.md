# Access the API package:
### `com.alonsoaliaga.betterbackpacks.api.BetterBackpacksAPI`

# Available methods
## boolean isPlayerLoaded(Player player)  (🔰 PREMIUM ONLY)
Returns whether or not the player was loaded in cache. Returns false if player is null or Free version.
## ItemStack createBackpack(int tier)
Create backpack with specific tier.
## ItemStack createBackpack(@Nonnull String texture, int tier)
Create backpack with specific texture and tier.
## ItemStack createBackpack(@Nonnull String texture, int tier, String displayName)
Create backpack with custom texture, tier and displayname.
## ItemStack createBackpack(int tier, int customModelData)
Create backpack with custom tier and custom model data. (CustomModelData is 🔰 PREMIUM ONLY)
## ItemStack createBackpack(@Nonnull String texture, int tier, String displayName, int customModelData)
Create backpack with custom texture, tier and custom model data. (CustomModelData is 🔰 PREMIUM ONLY)
## boolean openUniqueBackpacksGUI(Player player)
Open unique backpacks GUI for player. Returns false if not success.
## boolean openUpgradesShop(Player player) (🔰 PREMIUM ONLY)
Open upgrades shop GUI for player. Returns false if not success or shop is disabled.
## boolean openSkinsShop(Player player) (🔰 PREMIUM ONLY)
Open skins shop GUI for player. Returns false if not success or shop is disabled.
## boolean openShortcutsMenu(Player player)  (🔰 PREMIUM ONLY - PENDING)
Opens shortcuts menu for player. Returns false if player is not loaded, null or Free version.
## boolean openBackpackShortcutsMenu(Player player)  (🔰 PREMIUM ONLY - PENDING)
Opens backpacks shortcuts menu for player. Returns false if player is not loaded, null or Free version.
## boolean openCraftingShortcutsMenu(Player player)  (🔰 PREMIUM ONLY - PENDING)
Opens crafting shortcuts menu for player. Returns false if player is not loaded, null or Free version.
## boolean isBackpackItem(ItemStack itemstack)
Returns if itemstack is a backpack item or not. This ignores corrupted backpacks.
## boolean isSkinItem(ItemStack itemstack) (🔰 PREMIUM ONLY)
Returns if itemstack is a skin item or not. This ignores corrupted skins.
## ItemStack createSkinItem(@Nonnull String displayName, @Nullable List<String> lore, @Nonnull String texture, @Nullable String rename) (🔰 PREMIUM ONLY)
Creates a skin item with selected displayname, lore, texture and rename.
## ItemStack createSkinItem(@Nonnull String displayName, @Nullable List<String> lore, @Nonnull String texture, @Nullable String rename, int customModelData) (🔰 PREMIUM ONLY)
Creates a skin item with selected displayname, lore, texture, rename and custom model data.
## ItemStack createSkinItem(@Nonnull String displayName, @Nullable List<String> lore, @Nonnull String texture, @Nullable String rename, boolean strict, @Nonnull String permission, @Nonnull String cannotApplyPermission) (🔰 PREMIUM ONLY)
Creates a skin item with selected displayname, lore, texture, rename, strict behavior, permission and no permission to apply message. This method is specially to create skin items with "strict" category which asks the player to HAVE the permission to apply the upgrade.
## ItemStack createSkinItem(@Nonnull String displayName, @Nullable List<String> lore, @Nonnull String texture, @Nullable String rename, boolean strict, @Nonnull String permission, @Nonnull String cannotApplyPermission, int customModelData) (🔰 PREMIUM ONLY)
Creates a skin item with selected displayname, lore, texture, rename, strict behavior, custom model datam, permission and no permission to apply message. This method is specially to create skin items with "strict" category which asks the player to HAVE the permission to apply the upgrade.
## boolean isSkinItem(ItemStack itemStack) (🔰 PREMIUM ONLY)
Returns if the item provided is a skin for backpacks.
## boolean isPluginItem(ItemStack itemStack)
Returns if the item provided is an item created by BetterBackpacks plugin.
## @Nullable ItemType getPluginItemType(ItemStack itemStack)
Returns the type of the item provided. Can be null if it's not a BetterPackpack plugin item.\
Can return ItemType.BACKPACK, ItemType.SKIN or ItemType.UPGRADE in 🔰 PREMIUM VERSION and ItemType.BACKPACK in Free version.
## boolean isPremium()
Returns if plugin is Pro version or Free version.

# Available events:
## BackpackCraftEvent
When player crafts a backpack.
## BackpackOpenEvent
When player opens backpack.
## BackpackCloseEvent
When player closes backpack.
## BackpackTankUseEvent
When player uses backpack tank. Deposits or takes out liquid.
## BackpackSkinApplyEvent (🔰 PREMIUM ONLY)
When player applies a skin to a backpack.
## BackpackSkinPurchaseEvent (🔰 PREMIUM ONLY)
When player purchases a skin from skins store.
## BackpackUpgradeEvent (🔰 PREMIUM ONLY)
When player applies an upgrade to a backpack.
## BackpackUpgradePurchaseEvent (🔰 PREMIUM ONLY)
When player purchases an upgrade from upgrade store.
## BackpackCraftingTableOpenEvent (🔰 PREMIUM ONLY)
When player opens portable crafting table. (Backpack with crafting table upgrade)
## PlayerRegisterEvent (🔰 PREMIUM ONLY)
When player is registered in database. (New players)

# ⚠ You can use Free version to create addons or add support in your plugin. Free version contains methods and events from Pro version, however they are not used and never fired.