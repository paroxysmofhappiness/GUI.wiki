For first you need to create Notification object.
And initialize its parameters.
```lua
	local Notification = {}
	Notification.identity = 'Here you can write your identity text' -- or can send here real identity of script.
	
	local title = {}
	title.text = 'Title'
	title.color = '1fdbb5'
		
	local txt = {}
	txt.text = 'Text Message'
	txt.color = 'fff'
	
	Notification.title = title
	Notification.text = txt 
	Notification.time = 15 -- in seconds
	
	local img_1 = Renderer.LoadImage('resource/flash3/images/heroes/crystal_maiden_alt1.png')
	local image_1 = {}
	image_1.img = img_1
	image_1.w = 57
	image_1.h = 32
	
	local img_2 = Renderer.LoadImage('resource/flash3/images/items/cyclone.png')
	local image_2 = {}
	image_2.img = img_2
	image_2.w = 44
	image_2.h = 32
	
	Notification.img_1 = image_1
	Notification.img_2 = image_2
```
After you simply need to add it to the system.
```lua
	GUI.AddNotification(Notification)
```
That's all, you don't need to initialize GUI.

Here is a script example:
```lua
local NTC = {}
NTC.Identity = 'notice_test'

NTC.FUU = {
	[1] = "No purpose or place.\r\nWe have no Great War.\r\nNo Great Depression.\r\nOur great war is a spiritual war.\r\nOur great depression is our lives.\r\nWe've all been raised on television\r\nto believe that one day\r\nwe'd all be millionaires,\r\nand movie gods,\r\nand rock stars,\r\nbut we won't.",
	[2] = "First you've gotta know - not fear,\r\nknow - that someday you're gonna die.",
	[3] = "If we are God's unwanted children,\r\nso be it!",
	[4] = "I am Jack's wasted life.",
	[5] = "I am Jack's smirking revenge.",
	[6] = "It's only after we've lost everything\r\nthat we're free to do anything."
}

NTC.Inc = 0

function NTC.OnDraw()
	if GUI == nil then return end
	if not GUI.Exist(NTC.Identity) then
		local GUI_Object = {}
		GUI_Object["perfect_name"] = 'Notices'
		GUI_Object["perfect_desc"] = 'Description'
		GUI_Object["perfect_author"] = 'paroxysm'
		GUI_Object["perfect_version"] = 170702 -- use 0 for any version
		-- GUI_Object["hero"] = GUI.HeroesList['npc_dota_hero_tiny'] -- only when you initiate in hero cat
		GUI_Object["category"] = GUI.Category.General
		GUI.Initialize(NTC.Identity, GUI_Object)
		
		GUI.AddMenuItem(NTC.Identity, NTC.Identity .. "text", "Text", GUI.MenuType.Key, "T", NTC.TextNotice, 1)
		GUI.AddMenuItem(NTC.Identity, NTC.Identity .. "imagetext", "Image Text", GUI.MenuType.Key, "O", NTC.ImageText, 1)
		GUI.AddMenuItem(NTC.Identity, NTC.Identity .. "imagetextimage", "Image Text Image", GUI.MenuType.Key, "N", NTC.ImageTextImage, 1)
	end
end
    
function NTC.TextNotice()	
	local Notification = {}
	Notification.identity = NTC.Identity
	
	local title = {}
	title.text = NTC.Inc .. " || " .. os.clock()
	title.color = '1eab07'
	
	Notification.title = title
	Notification.time = math.random(10, 30)
	Notification.width = 270 + math.random(50, 200)

	local txt = {}
	txt.text = 'Time to show: ' .. Notification.time .. "\r\n" .. NTC.FUU[math.random(1, 6)]
	txt.color = 'fff'
	
	Notification.text = txt

	GUI.AddNotification(Notification)
	NTC.Inc = NTC.Inc + 1
end

function NTC.ImageText()
	local Notification = {}
	Notification.identity = nil
	
	local title = {}
	title.text = 'Missing axe!'
	title.color = 'db1f1f'
	
	Notification.title = title
	
	local txt = {}
	txt.text = 'From top line'
	txt.color = 'fff'
	
	Notification.text = txt
	Notification.time = math.random(7, 13)

	local img_1 = Renderer.LoadImage('resource/flash3/images/miniheroes/axe.png')
	local image_1 = {}
	image_1.img = img_1
	image_1.w = 32
	image_1.h = 32
	Notification.img_1 = image_1
	
	GUI.AddNotification(Notification)
	NTC.Inc = NTC.Inc + 1
end

function NTC.ImageTextImage()
	local Notification = {}
	Notification.identity = 'Example'
	
	local title = {}
	title.text = 'BUY'
	title.color = '1fdbb5'
	
	Notification.title = title
	Notification.text = nil
	Notification.time = math.random(7, 15)
	
	local img_1 = Renderer.LoadImage('resource/flash3/images/heroes/crystal_maiden_alt1.png')
	local image_1 = {}
	image_1.img = img_1
	image_1.w = 57
	image_1.h = 32
	
	local img_2 = Renderer.LoadImage('resource/flash3/images/items/cyclone.png')
	local image_2 = {}
	image_2.img = img_2
	image_2.w = 44
	image_2.h = 32
	
	Notification.img_1 = image_1
	Notification.img_2 = image_2
	
	GUI.AddNotification(Notification)
	NTC.Inc = NTC.Inc + 1
end

return NTC
```