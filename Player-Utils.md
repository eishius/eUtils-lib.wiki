### Usage

**Using a function**
```lua 
function nameoffunction()
    eUtils:setNWInt("key name", 1 )
end
```
**Using a global**
```lua
local a = eUtils.Debug
a = true
```

### Examples
**Function: getNWInt( k, v )**
```lua
function Example()
    return eUtils:getNWInt("ExampleKey", 1 or 0)
end

--[[
    Breaking down the function.
    function <name>() this is the name of the function.
    So Example(), return is what the function will return when called.
    What does the function eUtils:getNwInt(<key>, <value>). The function get a nw int so a number value 
    the <key> is a key so "key", <value> is a number value by defualt its 0.
]]
```

**Function: setNWInt( k, v )**
```lua
function Example()
    return eUtils:setNWInt("ExampleKey", 22)
end

--[[
    Breaking down the function.
    function <name>() this is the name of the function.
    So Example(), return is what the function will return when called.
    What does the function eUtils:setNwInt(<key>, <value>). The function sets a nw int so a number value 
    the <key> is a key so "key", <value> is a number value by defualt its 0.
]]
```

**Function: getNWBool(k, f )**
```lua
function Example()
    return eUtils:getNWBool("Example.bool", false)
end

--[[
    Breaking down the function.
    function <name>() this is the name of the function.
    So Example(), return is what the function will return when called.
    What does the function eUtils:getNWBool(<key>, <fallback>). The function get a nw bool so a true or false value 
    the <key> is a key so "key", <fallback> is a true or false value by defualt its false.
    It will get the NWBool and return it.
]]
```

**Function: setNWBool(k, v )**
```lua
function Example()
    return eUtils:setNWBool("Example.bool", true)
end

--[[
    Breaking down the function.
    function <name>() this is the name of the function.
    So Example(), return is what the function will return when called.
    What does the function eUtils:setNWBool(<key>, <value>). The function will set a nw bool so a true or false value 
    the <key> is a key so "key", the <value> is a true or false value by defualt its false.
    It will set the NWBool to the value so in this case false.
]]
```

**Function: getNWString(k, f )**
```lua
function Example()
    return eUtils:getNWString("Example.string", false)
end

--[[
    Breaking down the function.
    function <name>() this is the name of the function.
    So Example(), return is what the function will return when called.
    What does the function eUtils:getNWString(<key>, <fallback>). The function get a nw string so a value 
    the <key> is a key so "key", <fallback> is a true or false value by defualt its false.
    It will get the NWstring and return it.
]]
```

**Function: setNWString(k, v )**
```lua
function Example()
    return eUtils:setNWString("Example.string", "nerd")
end

--[[
    Breaking down the function.
    function <name>() this is the name of the function.
    So Example(), return is what the function will return when called.
    What does the function eUtils:setNWString(<key>, <value>). The function get a nw string so a value 
    the <key> is a key so "key", <value> is a string value by defualt its "".
    It will set the NWstring to the value and return it.
]]
```


**Function: getNWFloat(k, f )**
```lua
function Example()
    return eUtils:setNWString("Example.string", "nerd")
end

--[[
    This function is just like getNWInt so it works the same
]]
```


**Function: setNWFloat(k, v )**
```lua
function Example()
    return eUtils:setNWFloat("Example.float", 1)
end

--[[
    This function is just like setNWInt so it works the same
]]
```

**Function: getNWAngle(k, f )**
```lua
function Example()
    return eUtils:getNWFloat("Example.angle", false)
end

--[[
    Read the wiki on GetNWAngle I am to lazy to explain how this one works
]]
```

**Function: setNWAngle(k, f )**
```lua
function Example()
    local angle = Angle(1, 1, 1)
    return eUtils:setNWFloat("Example.angle", angle)
end

--[[
    Read the wiki on SetNWAngle I am to lazy to explain how this one works
]]
```

### Source Code
```lua
// Nw Utils

// Util: NWInt
function eUtils:setNWInt( k, v )
    if k == nil or v == nil then return end 
    return self:SetNWInt(k, v)
end 

function eUtils:getNWInt( k, f )
    if k == nil or f == nil then return end 
    return self:GetNWInt(k, f)
end

// Util: NWBool
function eUtils:setNWBool( k, v )
    if k == nil or v == nil then return end 
    return self:SetNWBool(k, v)
end 

function eUtils:getNWBool( k, f )
    if k == nil or f == nil then return end 
    return self:GetNWBool(k, f)
end

// Util: NwString
function eUtils:setNWString( k, v )
    if k == nil or v == nil then return end 
    return self:SetNWString(k, v)
end 

function eUtils:getNWString( k, f )
    if k == nil or f == nil then return end 
    return self:GetNWString(k, f)
end

// Util: NWFloat
function eUtils:setNWFloat( k, v )
    if k == nil or v == nil then return end 
    return self:SetNWFloat(k, v)
end 

function eUtils:getNWFloat( k, f )
    if k == nil or f == nil then return end 
    return self:GetNWFloat(k, f)
end

// Util: NWAngle
function eUtils:setNWAngle( k, v )
    if k == nil or v == nil then return end 
    return self:SetNWAngle(k, v)
end 

function eUtils:getNWAngle( k, f )
    if k == nil or f == nil then return end 
    return self:GetNWAngle(k, f)
end

// Util: NwAmount 
function eUtils:nwInt( a, k, v )
    return self:getNWInt( k, v ) >= a and true or false
end 

// Util: nwBool 
function eUtils:nwBool( b, k, f )
    return self:getNWBool(k, f) >= b and true or false 
end 


// Util: nwString
function eUtils:nwString( str, k, f )
    return self:getNWBool(k, f) >= str and "" or tostring( str )
end 

// Util: nwFloat
function eUtils:nwFloat( float, k, f )
    return self:getNWFloat(k, f) >= float
end 

// Util: nwAngle
function eUtils:nwAngle( ang, k, f )
    ang = Angle(22, 21, 52)
    return self:getNWAngle(k, f) >= ang or Angle(0, 0, 0)
end 

// Player Utils

// Util: getPlayerIP 
function eUtils.getPlayerIP( b )
    if ( b == true ) then 
        string.sub( tostring( self:IPAddress() ), 1, string.find( tostring( self:IPAddress() ), ":", 1) )
    else
        return self:IPAddress()
    end 
end
// Util: getPlayer32Bit
function eUtils.getPlayer32Bit( b )
    if ( b == true ) then 
        string.Replace( self:SteamID(), ":", "_") or string.lower( string.Replace( self:SteamID(), ":", "_") )
    else
        return self:SteamID()   
    end
end

// Util: getPlayer64Bit
function eUtils.getPlayer64Bit()
    return self:SteamID64()
end

// Util: getPlayerName()
function eUtils.getPlayerName()
    return self:Name()
end 

// Util: getPlayerNick()
function eUtils.getPlayerNick()
    return self:Nick()
end 

// Util: getPlayerRank()
function Utils.getPlayerRank()
    return self:GetUserGroup()
end

// Util: getPlayerOwnerID
function eUtils.getPlayerOwnerID( sid )
    return self:OwnerSteamID64()
end 

// Util: getPlayerLink()
function eUtils.getPlayerLink()
    local str = ""
    str = str .. "https://steamcommunity.com/id/" .. self:SteamID64() .. "/"
    return str
end 
```

