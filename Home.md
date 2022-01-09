# Using pe-lualib

Add the following line before any other files in fxmanifest.lua.

```lua
shared_script '@pe-lualib/init.lua'
```

## Globals

### import
Similar to importing files through the fxmanifest, but using an in-line function for similar usage as the require function and supporting lazy-loading.

```lua
local ServerCallback = import 'callbacks'
-- or you can utilise import.callbacks directly	
```

### lib

An alias for `exports['pe-lualib']` that caches the function and uses the standard `.` operator instead of `:` self.

### SetInterval

Simple loop creation replicating the functionality of V8's [setInterval](https://github.com/citizenfx/fivem/blob/master/data/shared/citizen/scripting/v8/timer.js#L116-L132).

### ClearInterval

Clears a previously created interval.