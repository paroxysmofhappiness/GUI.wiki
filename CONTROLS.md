**CheckBox(script_identity, control_identity, name, type, isChecked)**

```lua
GUI.AddMenuItem(SE.Identity, SE.Identity .. "enabled", SE.Locale["enabled"], GUI.MenuType.CheckBox, 0)
```

**TextBox(script_identity, control_identity, name, type, default_value)**

```lua
GUI.AddMenuItem(SE.Identity, SE.Identity .. "textbox", SE.Locale["textbox"], GUI.MenuType.TextBox, "Default Value")
```

**ImageBox(script_identity, control_identity, name, type, max_selected_item, image_table, image_path, replace, size_x, size_y, callback_action, in_row)**

By default - draw hero list table, with 1 max selected item
Also you can send image_table with array like { ["key"] = "iconpath" }, and in image_path "" value (not nil) in this case image_path will be selected from image_table.

in_row - means how much elements will be displayed in a row.

```lua
GUI.AddMenuItem(SE.Identity, SE.Identity .. "heroes", SE.Locale["select"], GUI.MenuType.ImageBox, 2, nil, nil, nil, nil, nil, UpdateHeroesList)
```

**Label(script_identity, control_identity, name, type)**

```lua
GUI.AddMenuItem(SE.Identity, SE.Identity .. "countdown", SE.Locale["countdown"][GUI.SelectedLanguage], GUI.MenuType.Label)
```

**Key(script_identity, control_identity, name, type, default_value, callback_action)**

```lua
GUI.AddMenuItem(SE.Identity, SE.Identity .. "combokey", SE.Locale["reset"], GUI.MenuType.Key, "F", Reset)
```

**Button(script_identity, control_identity, name, type, callback_action, size)**

```lua
GUI.AddMenuItem(SE.Identity, SE.Identity .. "update", SE.Locale["update"], GUI.MenuType.Button, OnClick, SE.Locale["size"])
```

**Slider(script_identity, control_identity, name, type, from, to, default_value)**

```lua
GUI.AddMenuItem(SE.Identity, SE.Identity .. "slider", SE.Locale["slider"], GUI.MenuType.Slider, -5, 5, 1)
```

**OrderBox(script_identity, control_identity, name, type, image_table, image_path, replace, size_x, size_y, callback_action)**
Also you can send image_table with array like { ["key"] = "iconpath" }, and in image_path "" value (not nil) in this case image_path will be selected from image_table.

```lua
GUI.AddMenuItem(SE.Identity, SE.Identity .. "orderheroes", SE.Locale["orderbox"], GUI.MenuType.OrderBox, nil, nil, nil, nil, nil, UpdateHeroesList)
```

**SelectBox(script_identity, control_identity, name, type, array, default_selected_value, max_selected_item, callback_action)**

```lua
local arr  = {
	["english"] = {
		["one"] = "One",
		["two"] = "Two",
		["three"] = "Three",
		["four"] = "Four"
	},
	["russian"] = {
		["one"] = "Раз",
		["two"] = "Два",
		["three"] = "Три",
		["four"] = "Четыре"
	}
}
GUI.AddMenuItem(SE.Identity, SE.Identity .. "select", SE.Locale["selectbox"], GUI.MenuType.SelectBox, arr, { "three", "one" }, 2, UpdateSelect)
```

**GUI.MenuExist(script_identity, control_identity)**

Return true / false

**GUI.RemoveMenuItem(script_identity, control_identity)**