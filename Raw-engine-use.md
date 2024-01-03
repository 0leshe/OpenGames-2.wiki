# Object
Object is uniqe object thats have several options.
## Create object
### OE.createEmpty() _table_ object

|Type|Name|Desc|
|-|-|-|
|_bool_|**.Enabled**|Decides will be object wisible to render, objects and components finds.|
|_int_|**.ID**|ID of object in scene.|
|_table_|**.Transform**|Contains information about scale and position of object on scene.|
|_table_|**.Components**|Contains all components for this object. Check out Component or more information.|
|_function_|**:addToRender()**|Add object to render. Requires render mode.|
|_function_|**:setRenderMode(_int_ Render.renderTypes)**|Setting render mode. Check Render for more information.|
|_function_|**.upRenderOrder()**|If oject in render, set object draw of draw forward.|
|_function_|**.downRenderOrder()**|Same but backward.|
|_function_|**.toTopRenderOrder()**|Gets object render to top of all tops.|
|_function_|**:getComponent(_int_ Component.componentTypes)**|Try to find one type of component.|
|_function_|**:getComponentID(_table_ component)**|Gets ID of component.|
|_function_|**:remove()**|Delete object from render and scene.|

### OE.createObject() extends OE.createEmpty _int_ ID
Creating and adding object to current active scene. Return ID of create object. Check out scene managment for more info.
## Object.Transform
|Type|Name|Desc|
|-|-|-|
|_table_|**.Position**|position.|
|_table_|**.Scale**|scale.|
## Transform.Position
|Type|Name|Desc|
|-|-|-|
|_int_|**.x**|X of object in scene.|
|_int_|**.y**|Y of object in scene.|
## Transform.Scale
|Type|Name|Desc|
|-|-|-|
|_int_|**.Width**|Width of object in scene.|
|_int_|**.Height**|Height of object in scene.|
# Component
Components is things wich we add to object to make then look cool.
## Component.componentTypes
|Name|Value|
|-|-|
|SCRIPT|1|
|SPRITE|2|
|TEXT|3|
|MATERIAL|4|
|BOXCOLIDER|5|

Component types, duh.
## Component.createComponent(Object,componentType) _int_ ID
|Type|Name|Desc|
|-|-|-|
|_table_|Object|Object for adding component.|
|_int_|componentType|What type of component do we need to add.|

Create component of _n_ type for _Object_. Return ID of Component.

Every component have:
|Type|Name|Desc|
|-|-|-|
|_int_|**.type**|Component.componentTypes for this object|
|_int_|**.ID**|Number ID of component in this object|
|_bool_|**.Enabled**|Same usage as for object, visibility for finds|

To call that component use Object.Components[ID]
## Component.componentTypes.SCRIPT
|Type|Name|Desc|
|-|-|-|
|_string_|**.file**|File name in project storage. Check out Script for more information.|
|_table_|**.preVars**|In unity you can change vars in editor, soo when script executes its gets this values.|
## Component.componentTypes.MATERIAL
|Type|Name|Desc|
|-|-|-|
|_table_|**.Color**|Colors for this material.|
### Component.componentTypes.MATERIAL.Color
|Type|Name|Desc|
|-|-|-|
|_int_|**.First**|First color for GUI._object_. Like bg for buttons, input, color for text etc.|
|_int_|**.Second**|Second color for GUI._object_. Like fg for buttons, input etc.|
|_int_|**.Third**|Second color for GUI._object_. Like bgp for buttons and placeHolder text color for input etc.|
|_int_|**.Fourth**|Fourth color for GUI._object_. Like fgp for buttons and bgp input etc.|
|_int_|**.Fiveth**|Second color for GUI._object_. This is using only for fgp for input. Big ass object.|
## Component.componentTypes.TEXT
|Type|Name|Desc|
|-|-|-|
|_table_|**.Text**|All texts for this obj|
### Component.componentTypes.TEXT.Text
|Type|Name|Desc|
|-|-|-|
|_string_|**.Text**|Main text for exemple text, input or button.|
|_string_|**.PlaceHolder**|Place holder text for input only.|
|_string_|**.LocalizationText**|Name of localization text.|
|_string_|**.LocalizationPlaceHolder**|Same as for locText.|
## Component.componentTypes.SPRITE
|Type|Name|Desc|
|-|-|-|
|_string_|**.file**|Name of file for sprite. Should be loaded picture.|
## Component.componentTypes.BOXCOLIDER
**Object not ended, please, dont use it.**
|Type|Name|Desc|
|-|-|-|
|_bool_|**.isTrigger**|If colider trigger we can walk throught it, if not its will be like wall.|
|_table_|**.offsets**|Edit colide params. Its will + all params from object|
### Component.componentTypes.BOXCOLIDER.offsets
|Type|Name|Desc|
|-|-|-|
|_int_|**.x**|Offset for x.|
|_int_|**.y**|Offset for y.|
|_int_|**.Width**|Scale offset for width.|
|_int_|**.Height**|Scale offset for height.|
# Render
Adding object to render. Useful thing youknow?

## Render.renderTypes
|Name|Value|
|-|-|
|TEXT|1|
|PANEL|2|
|BUTTON|3|
|IMAGE|4|
|INPUT|5|
|SLIDER|6|
|SWITCH|7|
|COMBOBOX|8|
|PROGRESSINDICATOR|9|
|PROGRESSBAR|10|
Some types adds uniq vars, like onTouch .Roll() etc.
### renderTypes.BUTTON aditional vars
|Type|Name|Desc|
|-|-|-|
|_function_|**.onTouch**|Calls when button clicked|
|_string_|**.ButtonType**|Chooses type of button, more info below|
### renderTypes.INPUT aditional vars
|Type|Name|Desc|
|-|-|-|
|_function_|**.onInputFinished**|Calls when user ended inputing|
### renderTypes.SWITCH aditional vars
|Type|Name|Desc|
|-|-|-|
|_function_|**.onStateChanged**|Calls when switch change state|
|_bool_|**.State**|State of switch|
### renderTypes.SLIDER aditional vars
|Type|Name|Desc|
|-|-|-|
|_function_|**.onValueChanged**|Calls when user drags slider|
|_int_|**.maxValue**|Maximum slider value|
|_int_|**.minValue**|Minimum slider value|
|_int_|**.Value**|Current slider value|
### renderTypes.PROGRESSBAR aditional vars
|Type|Name|Desc|
|-|-|-|
|_int_|**.Value**|How full is progressbar|
### renderTypes.COMBOBOX aditional vars
|Type|Name|Desc|
|-|-|-|
|_table_|**.Items**|All items in that comboBox|
|_function_|**.addItem(name, onTouch, disabled)**|Adding item to comboBox|
|_function_|**.removeItem(name)**|Removes item from comboBox|
### renderTypes.PROGRESSINDICATOR aditional vars
|Type|Name|Desc|
|-|-|-|
|_bool_|**.Active**|Changes is indicator active|
|_function_|**.Roll**|Rolls indicator if active|
## Render.ButtonTypes
|Name|Value|
|-|-|
|Default|"button"|
|Rounded|"roundedButton"|
|Framed|"framedButton"|
## Render.clearRender()
Removes every object from render
## Render.removeFromRender(Object)
Remove individual object from render
## Render.redrawObject(Object)
Redraws object (remove and then adds again)
# Script
Scripts are cool guys 🔥
Defualt script:
`{Start = fuctnion, Update = function, SomeVar123 = "Hey!", yourFunction = function}`
Start called once when we reload scripts, and update calls every event\second (asap).
## Script.Execute(Script, ObjectThatCalls)
|Type|Name|Desc|
|-|-|-|
|_table_|Script|Goofy ahh script.|
|_table_|ObjectThatCalls|Object from what name will be called script.
## Script.getMethod(MethodName)
Find and return method from script.
## Script.Reload()
Reloading all scripts (execute them again)
# Input
## Input.getButton(keyCode) _bool_ pressed
Checks if button pressed
## Input.getButtonUp(keyCode) _bool_ released
Checks if button was released in this moment
## Input.getButtonDown(keyCode) _bool_ pressed
Checks if button was pressed in this moment
# Storage
## Storage.getFile(FileName) _any_ file
Returns file. Files are tables, raw(string) function, scripts, pictures(table).
## Storage.Export(File,Path)
Export file from project to OS filesystem
## Storage.Import(Path,Where)
Import file to project from OS filesystem
# LocalNetwork (LN)
**Works only if you have modem card**
|Type|Name|Value|
|-|-|-|
|_string_|**.MAC**|Addres of your internet card|
|_string_|**.ip**|Your current ip|
|_table_|**.CurrentConection**|Guess|
## LN.CurrentConection
|Type|Name|Value|
|-|-|-|
|_string_|**.ip**|Ip of host|
|_int_|**.port**|Port of connection|
|_int_|**.messageTrashhold**|How much messages are can be stored|
|_int_|**.lastPing**|Timestamp of last ping. Using only host|
|_int_|**.pingFreq**|With what delay ping other connections. Using only host|
|_int_|**.pingTrash**|How much one of connections can "ignore" us. Using only host|
|_table_|**.lastMessage**|Packed last message|
|_table_|**.messageHistory**|Literaly message history. Trashhold.|
|_table_|**.connections**|Bro. Using only host|
## LN.avialible() _bool_ avialible
Firstly use this, and if this is true, use other methods.
## LN.send(...)
Sending ... to host.
## LN.sendTo(ip, ...)
Send ... to _ip_. Only for host.
## LN.sendToAll(...)
Send ... to all connections. Only for host.
## LN.disconnect()
Guess what its doing.
## LN.connect(ip,port,onMessage)
## LN.host(ip,port,onMessage)
|Type|Name|Desc|
|-|-|-|
|_string_|ip|Ip of host.|
|_int_|port|Port of host.|
|_function_|onMessage|Will be called every time we get message.|
Host\connect ot host.
# OE
Main engine table. What are they writing there?
## OE.Project
|Type|Name|Desc|
|-|-|-|
|_table_|Storage|Storage of all project|
|_string_|Name|Name of project|
|_string_|IconFile|File of icon for project|
|_string_|FirstScene|Name of scene|
|_table_|Window|Window parameters|
|_table_|Localization|Localizations|
|_table_|Scenes|Scenes|
## OE.Project.Localization
Contains tables of localizations. Fox exemple:
`{['Russian'] = {["testLocalization"] = "ХЕЙ!"}, ['Engilish'] = {["testLocalization"] = "HEY!"}}`
## OE.Project.Window
|Type|Name|Desc|
|-|-|-|
|_int_|Width|Width of window|
|_int_|Hieght|Height of window|
|_int_|Color|Color of background window panel|
|_string_|Title|Titile(Name) of widnow|
# Scene
["SceneName"] = {

Storage = {["Storage file name"] = "local test = require('gui')"},

Localization = {"SameAsLocalizationsForProject"},

Name = "Scene Name",

Objects = {123123412 = {ID = 123123412, renderMode = 2}},

RenderObjects = {123123412 = {x=1,y=2,localX=2,localY=1,colors={pressed={background=0x233333}}, "GUI object"}}

}
## OE.deepcopy(OriginalTable) _table_ Copied table
Copy table without linking to others table.
## OE.initWindow([WorkSpace])
Creating\using workspace as window. Reloads all render and scripts.
## OE.exit()
Closes all scripts and just kills he self lol.
## OE.getProjectName() _string_ Project Nmae
.....
## OE.reloadScene()
Loading scene again
## OE.loadscene(SceneName)
Loading scene render and scripts.
## OE.tick()
Executes all scripts update things.
# After all
Hey! you made it to the end! Good luck!