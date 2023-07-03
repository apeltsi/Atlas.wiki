# Time in Atlas

## Time
To get the time when the Update method started use:
`Time.time`
To get the time when the Tick method started use:
`Time.tickTime`

Both of these measure the time from when the ECS was started.

You may also want to use `Time.trueTime` to get the Time when accessing the property.

## Delta Time (Time Between Frames or Ticks)
You can get the delta time between frames with 
`Time.deltaTime`

To get the time between ticks use
`Time.tickDeltaTime` (works on any tick-thread)

> Both of these functions are very useful for animations or physics calculations. Basically, anything that somewhat depends on time moving constantly. 