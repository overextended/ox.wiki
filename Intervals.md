Based on the setInterval function provided in V8. The following two functions are near-identical.

```lua
CreateThread(function()
	while true do
		print('hello', 'world')
		Wait(0)
	end
end)
```

```lua
SetInterval(function(...)
	print(...)
end, 0, 'hello', 'world')
```

We can easily modify the wait time for an interval or clear it after its creation.

```lua
local ontick = SetInterval(function(arg1, arg2)
    print(arg1, arg2)
end, 0, 'hello', 'world)

SetInterval(ontick, 1000)
ClearInterval(ontick)
```