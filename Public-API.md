# The Core AddOn and the Modules

SmartRes2's API has two parts: the core addon and the Bars/Themes modules, and is not complete. It will be finalized as development nears the end.

## Core AddOn

```lua
local core = LibStub("AceAddon-3.0"):GetAddon("SmartRes2")
```

### `:RegisterModuleOptions(moduleName, moduleOptions)`

Add and update SmartRes2' options GUI with a module's options table. Call this API during the module's `OnInitialize()` function or `ADDON_LOADED` or later in the loading process, after you have created things like the module's namespace or database defaults.

---@param `moduleName` a string, the module name whose options table you are adding to the core addon's options table. Module names are proper names and as such, the parameter should not be localized. If you wish to display a localized name in the GUI, use `moduleOptions.name = L["Some Name"]` in the module's options table.

---@param `moduleOptions` a table, containing the module's options that you are adding to the core addon's options table

**DO NOT** call `AceConfigRegistry:NotifyChange("SmartRes2")` as this is done for you!

```lua
core:RegisterModuleOptions(moduleName, moduleOptions)
```

### `:LocalizeTableKeys(inputTable)`

Iterates through a table in key, value in pairs and returns the localized keys if their values **are not** equal to `nil`. This is useful for an option where you want to compare, get, or set something without translating what you are using, yet still can display localized strings of the keys in the GUI.

You must add translations to SmartRes2 yourself by calling `LibStub("AceLocale-3.0"):NewLocale("SmartRes2)` to extend the localization table with your new entries. See the [Ace3 API docs](https://www.wowace.com/projects/ace3/pages/api/ace-locale-3-0) and the comment section for more information. You can create an independent localization table rather than extending SmartRes2. Both methods work.

---@param `inputTable` a table, which can be a hash table, associative table, or another type of table.

---@return `myTable` a table, with `myTable[key] = L[key]`

```lua
local myTable = core:LocalizeTableKeys(inputTable)
```

### `:Round(value[, decimals])`

Rounds `value` to N `decimals`. 0.5 or higher is rounded up, and 0.4 is rounded down.

---@param `value` a number, and `:Round()` verifies as such.

---@param `decimals` **OPTIONAL**, defaults to 0 if not specified, and it is verified as a number if provided.

---@return `roundedNum` a number, rounded to 0 or more decimal places.

```lua
local roundedNum = core:Round(1.35782, 3)
print(roundedNum)
-- > 1.358

local roundedNum = core:Round(1.35782)
print(roundedNum)
-- > 1 Technically, 1.0, as it remains a type of "float".
```
