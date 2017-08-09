Method for getting the best weapon for the highest skill of a dwarf now working.

function getWeaponSubTypeBySkill(skill)
  if(skill == 38) then
    return 1;
  end
  if(skill == 39) then
    return 3;
  end
  if(skill == 40) then
    return 16;
  end
  if(skill == 41) then
    return 5;
  end
  if(skill == 42) then
    return 2;
  end
  if(skill == 43) then
    return 4;
  end
end

function getSkillByWeaponSubtype(weapon)
  if(weapon == 3) then
    return 39;
  end
  if(weapon == 16) then
    return 40;
  end
  if(weapon == 5) then
    return 41;
  end
  if(weapon == 2) then
    return 42;
  end
  if(weapon == 4) then
    return 43;
  end
  if(weapon == 1) then
    return 38;
  end
end

function getItemType(item,sub)
  if(item:getSubtype()) then
    itemSubType = item:getSubtype();
  end
  if(item:getType()) then
    itemType = item:getType()
  end
  if(itemType > -1 and itemSubType == -1) then
    --print('Type-' .. itemType);
  end
  if(itemType > -1 and itemSubType > -1) then
    --print('Type-' .. itemType .. ' Subtype-' .. itemSubType .. ' - ' .. dfhack.items.getDescription(item,itemType) .. ' quality-' .. item.quality);
  end
  if(sub) then
    return itemSubType;
  end
  return itemType;
end

function count_this(to_be_counted)
  local count = -1
  local var1 = ""
  while var1 ~= nil do
      count = count + 1
      var1 = (to_be_counted[count])
  end
  count=count-1
  return count
end

local sharpMaterial = {
    [-1]=-1,--"Empty"
	[2]=0,--"SILVER"
    [3]=1,--"COPPER"
    [6]=2,--"BRONZE"
    [0]=3,--"IRON"
    [8]=4, --"STEEL",
	[25]=5--"ADAMANTINE"
  }
  local bluntMaterial = {
    [-1]=-1,--"Empty"
	[25]=0,--"ADAMANTINE"
	[6]=1,--"BRONZE"
    [3]=2,--"COPPER"
    [8]=3, --"STEEL"
	[0]=4,--"IRON"
    [25]=5 --"SILVER"
    }
  
  local skills = {38 --AXE
    ,39 --SWORD
    ,40 --DAGGER 
    ,41 --MACE
    ,42 --HAMMER
    ,43}; --SPEAR
  local weaponSubTypes = {0,--whip
    1, --battle axe
    2, --war hammer
    3, --short sword
    4, --spear
    5, --mace
    6, --crossbow
    7, --pick
    8, --bow
    9, --blowgun
    10, --pike
    11, --halberd
    12, --two handed sword
    13, --long sword
    14, --maul
    15, --great axe
    16, --dagger
    17, --scourge
    18, --flail
    19, --morningstar
    20, --scimitar
    21, --training axe
    22, --training sword
    23 --training spear
  }
------------------------------------------------------------------------------

local defs = df.global.world.raws.itemdefs
local entity = df.global.ui.main.fortress_entity
local highestQuality = -1;
local highestQualityID = -1;
local highestSubtype = -1;
local hightestMaterial = -1;

unit = dfhack.gui.getSelectedUnit();
print('-----------------------------------------------')
if(unit) then
	local name = dfhack.units.getVisibleName(unit);
	local trans = dfhack.TranslateName(name);
	print('Dwarf - ' .. trans);
	
  
	local highestNum = 38;
	local highestValue = 0;
	for k,v in pairs(skills) do
    local skill = dfhack.units.getNominalSkill(unit,v);
    if(skill > highestValue) then
			highestValue = skill;
			highestNum = v;
		end
	end
	print('Highest Skill-' .. df.job_skill[highestNum]);
  
	print('-----------------------------------------------')
  local favoredWeaponType = getWeaponSubTypeBySkill(highestNum);
  -- ITEM LOOP --
  for _,item in pairs(df.global.world.items.all) do
    if(tonumber(highestQuality) == -1 and item:getType() == 24) then
      highestQuality = item.quality;
      highestQualityID = item.id;
      highestSubtype = item:getSubtype();
      hightestMaterial = -1;
    end
    local type = item:getType();    
    if(type == 24) then --24=weapon type
      local itemWeaponType = item:getSubtype();
      print('-----------------------------------------------');
      print(dfhack.items.getDescription(item, 24));
      local matinfo = dfhack.matinfo.decode(item.mat_type,item.mat_index);
      --or k,v in pairs(item) do
      --  print('KEY-' .. k .. ' VALUE-' .. tostring(v));
      --end
      if(itemWeaponType == favoredWeaponType) then
          if(item.mat_type == 0) then--INORGANIC
            local materialOrder;
            if(itemType == 41 or itemType == 42) then --41=MACE,42=HAMMER
              materialOrder = bluntMaterial;
            else
              materialOrder = sharpMaterial;
            end
            for _,v in pairs(materialOrder) do
              local highestMatPriority = materialOrder[hightestMaterial];
              local thisPriority = materialOrder[item.mat_index];
              if(tonumber(thisPriority) >= tonumber(highestMatPriority)) then
                if(thisPriority == highestMatPriority) then --Same material
                  if(tonumber(item.quality) >= tonumber(highestQuality)) then
                    highestQuality = item.quality;
                    highestQualityID = item.id;
                    highestSubtype = item:getSubtype();
                    hightestMaterial = item.mat_index;
                  end
                else -- higher material
                  highestQuality = item.quality;
                  highestQualityID = item.id;
                  highestSubtype = item:getSubtype();
                  hightestMaterial = item.mat_index;
                end
              end
            end
          end
        end
      end
    end
	end
  if(not highestQualityID) then
    return;
  end
  local item = df.item.find(highestQualityID);
  print('Chosen Item - ' .. dfhack.items.getDescription(item, 24));
  print('HIGHEST LEVEL - ' .. item.quality);
  print('HIGHEST REF - ' .. item.id);
  print('HIGHEST SUBTYPE - ' .. tostring(item:getSubtype()));
  print('HIGHEST TYPE - ' .. getItemType(item,false));
  local material = dfhack.matinfo.decode(item.mat_type,item.mat_index);
  print('Material - ' .. tostring(material));
  
	--equip
  --Item Weapon Type 24