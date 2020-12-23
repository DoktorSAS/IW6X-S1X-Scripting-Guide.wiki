# Tactical Insertion
The [Tactical Insertion](https://callofduty.fandom.com/wiki/Tactical_Insertion#:~:text=Tactical%20Insertion%20is%20an%20equipment,or%20by%20shooting%20at%20it.) is a very famous item in the Call of Duty community. This item is often used by players who practice Trickshottin and Sniping. This simple script will allow you to implement the Tactical Insertion on Call of Duty Ghost as well.
```Lua
-- utils
players = {};

level:onnotify("connected", function (player)
    table.insert(players, player);
    
    player:onnotifyonce("disconnect", function ()
        for i, p in ipairs(players) do
            if p == player then
                table.remove(players, i);
                break;
            end
        end
    end)
end);
--

tactical_insertions = {};
for i = 0, 18, 1 do
    tactical_insertions[i] = {origin = nil, stick = nil, fx = nil, hud = nil};
end
local flarefx = game:loadfx("fx/misc/flare_ambient");
game:precachemodel("emergency_flare_iw6");

function makePersonalUsable(trig, plr)
    local players = players;

    for i, player in ipairs(players) do
        if player == plr then
            trig:enableplayeruse(player);
        else
            trig:disableplayeruse(player);
        end
    end       
end

function onPlayerSpawned(player)
    -- workaroud for tls stuff
    --player:takeallweapons();
    --player:clearperks();
    player:freezecontrols(0);
    player:setperk("specialty_tacticalinsertion", false, true);
    player:setactionslot(3, "", "flare_mp")
    player:giveweapon("flare_mp");
    player:givemaxammo("flare_mp");
    local equip = nil;
    local tactical_insertion_monitor = player:onnotify("grenade_fire", function (ent, weapName);
      
        if weapName ~= "flare_mp" then
            return;
        end
        local playerId = player:getentitynumber();

        local playerPos = player.origin;
        local groundPos = game:playerphysicstrace(vector:new(player.origin.x, player.origin.y, player.origin.z + 16), vector:new(player.origin.x, player.origin.y, player.origin.z - 2048));
        groundPos.z = groundPos.z + 1;

        if(player:isonground() == 0) then
            if(game:distance(playerPos, groundPos) > 48) then
                player:iclientprintlnbold("^1You can't use insertion here");
                player:givemaxammo("flare_mp");
                return;
            end
        end

        local glowStick = game:spawn("script_model", groundPos);
        glowStick.angles = player.angles;
        glowStick.team = player.team;
        glowStick.owner = player;
        glowStick:setmodel("emergency_flare_iw6");
        glowStick:playloopsound("emt_road_flare_burn");
        glowStick:makeusable(true);
        makePersonalUsable(glowStick, player);
        glowStick:sethintstring("Press ^3[{+activate}] ^7to take Insertion");
        glowStick:setcandamage(true);
        local tagAngles = glowStick:gettagangles("tag_fire_fx");
        local fxEnt = game:spawnfx(flarefx, glowStick:gettagorigin("tag_fire_fx"), game:anglestoforward(tagAngles), game:anglestoup(tagAngles));
        
        game:triggerfx(fxEnt);

        tactical_insertions[playerId] = {
            stick = glowStick,
            fx = fxEnt,
            origin = playerPos
        };

        function use_react()
            tactical_insertions[playerId].stick:delete();
            tactical_insertions[playerId].fx:delete();
            tactical_insertions[playerId] = {origin = nil, stick = nil, fx = nil};
            player:setperk("specialty_tacticalinsertion", false, true);
            player:setactionslot(3, "", "flare_mp");
            player:giveweapon("flare_mp");
            player:givemaxammo("flare_mp");
        end

        function damage_react(amount, attacker)
            if(attacker.team == player.team) then
                return;
            end
            attacker:setclientomnvar( "damage_feedback", "standard" );
            attacker:playlocalsound( "MP_hit_alert" );
            tactical_insertions[playerId].stick:delete();
            tactical_insertions[playerId].fx:delete();
            tactical_insertions[playerId] = {origin = nil, stick = nil, fx = nil};
            player:playlocalsound("mp_enemy_obj_captured");
            player:iclientprintlnbold("Your ^2tactical insertion^7 was ^1denied^7!");
        end

        tactical_insertions[playerId].stick:onnotify("trigger", use_react);
        tactical_insertions[playerId].stick:onnotify("damage", damage_react);
    end);

    local pID = player:getentitynumber();
    if tactical_insertions[pID].origin ~= nil then
        player:setorigin(tactical_insertions[pID].origin);
        player:setangles(tactical_insertions[pID].stick.angles);
        tactical_insertions[pID].stick:delete();
        tactical_insertions[pID].fx:delete();
        tactical_insertions[pID] = {origin = nil, stick = nil, fx = nil};
    end

    player:onnotifyonce("death", function ()
        tactical_insertion_monitor:clear();
    end);

end

local onPlayerConnected = function (player)
    local spawnlistener = player:onnotify("spawned_player", function() onPlayerSpawned(player) end);
    player:onnotifyonce("disconnect", function ()
        spawnlistener:clear();
    end);
end

level:onnotify("connected", onPlayerConnected);

print("==============================================");
print("IW6x Tactical Insertion Script Loaded");
print("Developed by GEEKiDoS, DoktorSAS & quaK");
print("==============================================");
```