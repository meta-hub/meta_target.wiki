### Example Use

**Point**
```lua
local function onSelect(targetData,itemData)
  print(targetData.name, targetData.label) --> my_shop_target Shop
  print(itemData.name, itemData.label) --> open_shop Open Shot
end

local function canInteract()
  return true
end

exports["meta_target"]:addPoint('my_shop_target', 'Shop', 'fas fa-home', vector3(123.4,456.7,789.0), 10.0, {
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