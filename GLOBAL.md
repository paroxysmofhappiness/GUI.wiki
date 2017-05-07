**GUI.Initialize(identity, cat, name, desc, author, hero_sub_cat)**

With this function, we can initialize our script in GUI system.

```lua
GUI.Initialize(RubickAS.Identity, GUI.Category.Heroes, "Rubick Auto Steal", "Steal abilitys", "paroxysm", "npc_dota_hero_rubick")
```

**GUI.Exist(identity)**

This function checks to see if our script was initialized.

```lua
GUI.Exist(RubickAS.Identity)
```

**GUI.Set(key, value)**

**GUI.Get(key, isTable = optional)**

if isTable = 1 return table value

**GUI.IsEnabled(key)**

return true or false

> GUI provides some global functions.

**getKeysSortedByValue(table, sort function)**

return sorted keys by values

```lua
	local a = { [1] = "F", [2] = "Z", [3] = "A" }
	for _, v in pairs(getKeysSortedByValue(a, function(a, b) return a < b end)) do
		Log.Write(v .. " " .. a[v])
	end
```
> 3 A 1 F 2 Z

**removeValue (table, value)**

removing value from table

**removeKey (table, key)**

removing element from table where key = key

**hasIValue (table, value)**

if ipairs has value 

**hasValue (table, value)**

if pairs has value 

**swapElements(table, keyfrom, keyto)**

swap elements in table

**Length (table)**

return count of elements in table

**hex2rgb (hex)**

return color from hex code

`	Renderer.SetDrawColor(hex2rgb("#273142"))`