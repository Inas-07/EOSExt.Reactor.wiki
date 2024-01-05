These events are mostly used in my own rundown. 

Turn to AWO if you are used to that, which turns out to be a decent option :) .

## Start up inactive reactor
```
{
    "Trigger": 0,
    "Type": 150,
    "Layer": 0, // layer of the reactor (This assume there's only 1 reactor in a layer)
    "Delay": 0.0
}
```

## Complete current reactor wave
This could be used to complete Reactor wave with verification type "BY_WARDEN_EVENT".
```
{
    "Trigger": 0,
    "Type": 151,
    "Layer": 0, // layer of the reactor (This assume there's only 1 reactor in a layer)
    "Delay": 0.0
}
```