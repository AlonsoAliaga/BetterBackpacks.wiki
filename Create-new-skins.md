To create new skins for the skin shop simply follow this format:
```yaml
Skins: #This is the main section, you don't need to copy this.
  developer-skin: #Select the identifier you want. MUST BE LOWERCASE.
    #Which texture you want?
    Texture: "ewogICJ0aW1lc3RhbXAiIDogMTU5NDQ0NjkyMDI5NiwKICAicHJvZmlsZUlkIiA6ICJlMWMxYTE5NDdlODY0MTRmODZiYjQyZDgyYTIxY2ZiOCIsCiAgInByb2ZpbGVOYW1lIiA6ICJBbG9uc29BbGlhZ2EiLAogICJ0ZXh0dXJlcyIgOiB7CiAgICAiU0tJTiIgOiB7CiAgICAgICJ1cmwiIDogImh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMTY4YWE3NGNjODg1NzgwNjBkMGZlM2JkOTA4YjM0ZjY5ZjEyZTA3ZjFmODljNWRkYzE1ZTZiZjYwZjA0Y2NjNiIKICAgIH0KICB9Cn0="
    #Backpack displayname?
    Displayname: "&5&lDeveloper Skin"
    #Permission to allow players buy this skin. Set to "none" to not require permission.
    Permission: "betterbackpacks.skin.developer"
    #If strict is true the Permission above IS REQUIRED (IF EXISTS) to apply the skin too. Not only to purchase.
    Strict: true
    #Price for this skin?
    Price: 100000
    #Since 1.3-BETA-PRO you can select an economy for each skin!
    Economy:
      #Economy type for this skin? Available types are: VAULT, PLAYER_POINTS, TOKEN_MANAGER and LEVEL.
      Type: "VAULT"
      #Ignore this for now.
      Material: "DIAMOND"
    #Want to set a custom model data for this skin? (1.14+ ONLY)
    Custom-model-data: 0
    #This means the item will be renamed with the new name.
    #Set to "none" or remove the "Rename" section to not rename the item.
    #Make sure you tell buyers that the item renames the backpack or they MIGHT complain.
    Rename: "&5&lDeveloper backpack"
    Shop-lore:
    - "&7Love the developer? We all do!"
    - "&7Price: &a{PRICE}"
    - ""
    - "&7Your backpack will be renamed"
    - "&7to: &r{RENAME}&r"
    - ""
    - "&eClick to purchase."
    Item:
    - "&7Love the developer? We all do!"
    - ""
    - "&7Your backpack will be renamed"
    - "&7to: &r{RENAME}&r"
    - ""
    - "&eApply this skin to your backpack."
    No-permission-message: "&cYou don't have permission to purchase this skin! Purchase a rank on &bstore.yournetwork.net&c!"
    Not-enough-money-message: "&cYou cannot afford this skin :("
    #This is sent ONLY if player doesn't have permission for this skin AND Strict is enabled.
    #This is saved inside the skin item so modifying it AFTER the item is created will take NO EFFECT.
    #Make sure you decide which message to save.
    Cannot-apply-permission: "&cYou cannot apply this skin! You require &b[MVP]&c rank, purchase it on &bstore.yournetwork.net&c!"
```