# Debug Class

The debug class has multiple useful functions. You may use Debug.Log(), Debug.Warning() or Debug.Error() to log into the console and a log file. This has some benefits over the default Console.WriteLine(). Some being:
* Logs show up in Telescope
* Logs are formatted automatically
* Logs are outputted into a log file, allowing debugging after running your app
* Logs are categorized

> The debugger runs in a different process by default, which means that it will be able to save all logs even if your app crashes. 
> This can be disabled with the `--disable-multi-process-debugging` launch argument or by calling `Atlas.DisableMultiProcessDebugging()` before the logger has started.

## Debug Markers

Sometimes you might want to visualize some processes without creating a new entity just for that visualization. Debug markers allow you to render simple squares and lines to help with development. 

> Note: Debug markers are not visible in Release builds

## `Debug.Marker(position, (color), (size))`

Renders a simple square with a color and a size at the given coordinate:
```cs
using SolidCode.Atlas;
// ...
// A blue square at (0,0)
Debug.Marker(new Vector2(0,0));
// A red square at (5,4)
Debug.Marker(new Vector2(5,4), new Vector4(1,0,0,1));
// A green square at (-1,0) that is 20 pixels wide
Debug.Marker(new Vector2(-1,0), new Vector4(0,1,0,1), 20);
```

> Debug Markers use the World Space for their position, and pixels as their size

## `Debug.Line(start, end, (color), (width))`

```cs
using SolidCode.Atlas;
// ...
// A blue line from (0,0) to (1,1)
Debug.Line(new Vector2(0,0), new Vector2(1,1));
// A red line from (0,0) to (1,1)
Debug.Line(new Vector2(0,0), new Vector2(1,1), new Vector4(1,0,0,1));
// A green line from (0,0) to (1,1) that is 20 pixels wide
Debug.Line(new Vector2(0,0), new Vector2(1,1), new Vector4(0,1,0,1), 20);
```

# Telescope (Alpha)

Telescope is a browser-based debugging tool that automatically connects to any running debug instance of Atlas. It is still quite early in development but should give you some idea of how your app is performing.

To use Telescope open a browser and open `localhost:8787` when your app is running (Note that Telescope is only active in Debug builds!)

# Breakpoints

Atlas will by default try running the debugger and app in two different processes. This will likely lead to issues with some debuggers, such as breakpoints not working. You can resolve this by running Atlas with the `--disable-multi-process-debugging` argument, which will force Atlas to run the App and debugger in the same process.

> **Warning**: While Atlas is fully capable of running with Multi-Process Debugging off, some logs may not be correctly saved to disk.

