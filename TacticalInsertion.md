# Tactical Insertion
The [Tactical Insertion](https://callofduty.fandom.com/wiki/Tactical_Insertion#:~:text=Tactical%20Insertion%20is%20an%20equipment,or%20by%20shooting%20at%20it.) is a very famous item in the Call of Duty community. This item is often used by players who practice Trickshottin and Sniping. This simple script will allow you to implement the Tactical Insertion on Call of Duty Ghost as well.
```Lua
local tactical_insertions = {};
for i = 0, 18, 1 do
    tactical_insertions[i] = { origin = nil, stick = nil, fx = nil, hud = nil};
end
local flarefx = game:loadfx("fx/misc/flare_ambient");
game:precachemodel("emergency_flare_iw6");

function onPlayerSpawned(player)
    -- workaroud for tls stuff
    --player:takeallweapons();
    --player:clearperks();
    player:setperk("specialty_tacticalinsertion", false, true);
    player:setactionslot(3, "", "flare_mp")
    player:giveweapon("flare_mp");
    local equip = nil;
    local tactical_insertion_monitor = player:onnotify("grenade_fire", function (ent, weapName)
      
        if weapName ~= "flare_mp" then
            player:takeweapon( weapName );
            return;
        end
        local playerId = player:getentitynumber();

        local playerPos = player.origin;
        local groundPos = game:playerphysicstrace(vector:new(player.origin.x, player.origin.y, player.origin.z + 16), vector:new(player.origin.x, player.origin.y, player.origin.z - 2048));
        groundPos.z = groundPos.z + 1;

        local glowStick = game:spawn("script_model", groundPos);
        glowStick.angles = player.angles;
        glowStick.team = player.team;
        glowStick.owner = player;
        glowStick:setmodel("emergency_flare_iw6");
        glowStick:playloopsound("emt_road_flare_burn");
        glowStick:setcandamage( true );
        local tagAngles = glowStick:gettagangles("tag_fire_fx");
        local fxEnt = game:spawnfx(flarefx, glowStick:gettagorigin("tag_fire_fx"), game:anglestoforward(tagAngles), game:anglestoup(tagAngles));
        
        game:triggerfx(fxEnt);

        tactical_insertions[playerId] = {
            stick = glowStick,
            fx = fxEnt,
            origin = playerPos
        };

        if tactical_insertions[playerId].hud == nil then
            tactical_insertions[playerId].hud = game:newclienthudelem(player);
            tactical_insertions[playerId].hud.alpha = 1;
            tactical_insertions[playerId].hud.font = "bigfixed";
            tactical_insertions[playerId].hud.fontscale = 0.5;
            tactical_insertions[playerId].hud.alignx = "center";
            tactical_insertions[playerId].hud.aligny = "center";
            tactical_insertions[playerId].hud.vertalign = "center";
            tactical_insertions[playerId].hud.horzalign = "center";
            tactical_insertions[playerId].hud:settext("");
        end
    end);
    local get_tactical_insertion;
    game:ontimeout(function()
        get_tactical_insertion = game:oninterval( function()
            local playerId = player:getentitynumber();
            
            if tactical_insertions[playerId].origin ~= nil and game:distance(player.origin, tactical_insertions[playerId].origin) < 50 then
                if tactical_insertions[playerId].hud ~= nil then
                    tactical_insertions[playerId].hud:settext("Press ^3[{+activate}] ^7to take Insertion");
                end
                if player:usebuttonpressed() == 1 then
                    tactical_insertions[playerId].stick:delete();
                    tactical_insertions[playerId].fx:delete();
                    tactical_insertions[playerId].hud:destroy();
                    tactical_insertions[playerId] = { origin = nil, stick = nil, fx = nil, hud = nil};
                    player:setperk("specialty_tacticalinsertion", false, true);
                    player:setactionslot(3, "", "flare_mp")
                    player:giveweapon("flare_mp");
                    player:givemaxammo("flare_mp");
                end
            elseif tactical_insertions[playerId].hud ~= nil then
                tactical_insertions[playerId].hud:settext("");
            end
        end, 100)
    end, 1000);
        

    local pID = player:getentitynumber();
    if tactical_insertions[pID].origin ~= nil then
        player:setorigin(tactical_insertions[pID].origin);
        player:setangles(tactical_insertions[pID].stick.angles);
        tactical_insertions[pID].stick:delete();
        tactical_insertions[pID].fx:delete();
        tactical_insertions[pID] = { origin = nil, stick = nil, fx = nil};
    end

    player:onnotifyonce("death", function ()
        tactical_insertion_monitor:clear();
        get_tactical_insertion:clear();
    end);

end

local onPlayerConnected = function (player)
    local spawnlistenr = player:onnotify("spawned_player", function() onPlayerSpawned(player) end);
    player:onnotifyonce("disconnect", function ()
        spawnlistenr:clear();
    end)
end

level:onnotify("connected", onPlayerConnected);

print("==============================================");
print("IW6x Tactical Insertion Script Loaded");
print("Developed by GEEKiDoS, DoktorSAS & quaK");
print("==============================================");
```