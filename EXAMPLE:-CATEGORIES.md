```lua
local GUITest = {}
GUITest.Identity = 'beta_test'
GUITest.Identity1 = 'beta_test2'
GUITest.Identity2 = 'beta_test3'
GUITest.Identity3 = 'beta_test4'
GUITest.Identity4 = 'beta_test5'
GUITest.Identity5 = 'beta_test6'

local GUI_Object = {}
GUI_Object["perfect_name"] = 'Head'
GUI_Object["perfect_desc"] = 'desc'
GUI_Object["perfect_author"] = ''
GUI_Object["iscat"] = true
GUI_Object["category"] = GUI.Category.General

function GUITest.OnDraw()
	if GUI == nil then return end
	
	if not GUI.Exist(GUITest.Identity) then		

		local GUI_TestSub = {}
		GUI_TestSub["perfect_name"] = 'test 1'
		GUI_TestSub["perfect_desc"] = 'test 1 desc'
		GUI_TestSub["perfect_author"] = 'author 1'
		GUI_TestSub["cat"] = GUITest.Identity
		
		local GUI_TestSub2 = {}
		GUI_TestSub2["perfect_name"] = 'test 2'
		GUI_TestSub2["perfect_desc"] = 'test 2 desc'
		GUI_TestSub2["perfect_author"] = 'author 2'
		GUI_TestSub2["cat"] = GUITest.Identity
		GUI_TestSub2["iscat"] = true
				
		local GUI_TestSub3 = {}
		GUI_TestSub3["perfect_name"] = 'test 3'
		GUI_TestSub3["perfect_desc"] = 'test 3 desc'
		GUI_TestSub3["perfect_author"] = 'author 3'
		GUI_TestSub3["cat"] = GUITest.Identity2
							
		local GUI_TestSub4 = {}
		GUI_TestSub4["perfect_name"] = 'test 4'
		GUI_TestSub4["perfect_desc"] = 'test 4 desc'
		GUI_TestSub4["perfect_author"] = 'author 4'
		GUI_TestSub4["cat"] = GUITest.Identity2
		GUI_TestSub4["iscat"] = true
						
		local GUI_TestSub5 = {}
		GUI_TestSub5["perfect_name"] = 'test 5'
		GUI_TestSub5["perfect_desc"] = 'test 5 desc'
		GUI_TestSub5["perfect_author"] = 'author 5'
		GUI_TestSub5["cat"] = GUITest.Identity4

		
		GUI.Initialize(GUITest.Identity, GUI_Object)
		GUI.Initialize(GUITest.Identity1, GUI_TestSub)
		GUI.Initialize(GUITest.Identity2, GUI_TestSub2)
		GUI.Initialize(GUITest.Identity3, GUI_TestSub3)
		GUI.Initialize(GUITest.Identity4, GUI_TestSub4)
		GUI.Initialize(GUITest.Identity5, GUI_TestSub5)
	end
end

return GUITest
```