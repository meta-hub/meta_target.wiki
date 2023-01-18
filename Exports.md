### Example Use

**Point**
```lua
local function onSelect(targetData,itemData)
  print(targetData.name, targetData.label) --> my_shop_target Shop
  print(itemData.name, itemData.label) --> open_shop Open Shot
end

exports["meta_target"]:addPoint('my_shop_target', 'Shop', 'fas fa-home', vector3(123.4,456.7,789.0), 10.0, onSelect, {
  {
    name = 'open_shop',
    label = 'Open Shop'
  }
}, {
  foo = bar,
}, GetCurrentResourceName(), function(target,pos,ent,endPos,modelHash,isNetworked,netId,targetDist,entityType)
  return true
end)
```

**Model**
```lua
local function onSelect(targetData,itemData)
  print(targetData.name, targetData.label) --> my_sultan_target Sultan
  print(itemData.name, itemData.label) --> open_door Open Door
end

exports["meta_target"]:addModel('my_sultan_target', 'Sultan', 'fas fa-home', GetHashKey('sultan'), 10.0, onSelect, {
  {
    name = 'open_door',
    label = 'Open Door'
  }
}, {
  foo = bar,
}, GetCurrentResourceName(), function(target,pos,ent,endPos,modelHash,isNetworked,netId,targetDist,entityType)
  return true
end)
```

**Models**
```lua
local function onSelect(targetData,itemData)
  print(targetData.name, targetData.label) --> my_cars_target Cars
  print(itemData.name, itemData.label) --> open_door Open Door
end

local models = {
  GetHashKey('sultan'), -- can use GetHashKey
  'buffalo'             -- or use model name
}

exports["meta_target"]:addModels('my_sultan_target', 'Sultan', 'fas fa-home', models, 10.0, onSelect, {
  {
    name = 'open_door',
    label = 'Open Door'
  }
}, {
  foo = bar,
}, GetCurrentResourceName(), function(target,pos,ent,endPos,modelHash,isNetworked,netId,targetDist,entityType)
  return true
end)
```