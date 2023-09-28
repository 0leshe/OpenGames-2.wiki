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
|Name|Name|Desc|
|-|-|-|
|_table_|Object|Object for adding component.|
|_int_|componentType|What type of component do we need to add.|

Create component of _n_ type for _Object_. Return ID of Component. 

To call that component use Object.Components[ID]
## Component.componentTypes.SCRIPT

***
We will add more info soon.