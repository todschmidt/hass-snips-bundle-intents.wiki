```yaml
---
HassTurnOn:
  slots:
    - name, entity
  training_examples:
    - turn on [garage door switch](name)
    - turn on [outside lights](name)
    - turn on the [bedroom lights](name)
    - turn on the [lights](name)
    - turn the [switch](name) on
    - turn the [light](name) on
    - turn the [living room lights](name) on
    - turn [media player](name) on
    - turn [switch](name) on
    - turn [lights](name) on
```

@rychardeh: I've been playing with using two slots, one for room/location and one for device/fixture which I actually have separated into two intents, one oriented towards lighting and the other devices.  It works but I've not convinced myself it's a good direction yet (especially the two intents).  Still, hopefully the utterance examples are useful:

```
Keep the [living room](room) [lamp](fixture) on
Turn the [kitchen](room) [pendant](fixture) on
Turn the [basements](room) lights on
Turn on all the [kitchen](room) lights
Turn the [garden](room) [tree](fixture) lights on
Turn the [christmas](room) [tree](fixture) lights on
Switch on the [christmas](room) [tree](fixture) lights
Turn onthe [garden](room) [tree](fixture) lights
Put the [basements](room) lights on
Put the [cellar](room) light on
Switch the [basement](room) [floor lamp](fixture) on
Switch the [bedroom](room) [lamp](fixture) on
Switch on the [living room](room) [pendant](fixture)
Turn the [dining room](room) light on
Switch the [dining room](room) [ceiling](fixture) light on
[Living room](room) pendant on
Lights on in the [kitchen](room) please
Switch the [porch](room) light on
turn on the [hallway](room) lights
Turn on all the lights in the [study](room)
Turn on the [table lamp](fixture)
Turn on the [floor lamp](fixture)
Turn on the [study](room) [floor lamp](fixture)
Tunn on the [study](room) [table lamp](fixture)
Turn on the [study](room) [lamp](fixture)
Turn on the [study](room) [pendant](fixture) light
Turn on the [study](room) lights
```

and

```
Turn the [garden](room) [step](device) lights on
Turn on the [garden](room) [tree](device) lights
Turn the [rice cooker](device) switch on
Turn on the [study](room) [switch](device)
Turn on the [dishwasher](device)
Turn on the [fridge](device)
Turn on the [bedroom](room) [fan](device)
Turn on the [living room](room) [fan](device)
Turn on the [toaster](device)
Turn on the [rice cooker](device)
Turn on the [boiler](device)
Turn on the [electric blanket](device)
Turn on the [basement](room) [switch](device)
Turn on the [fan](device)
Switch the [washing machine](device) on
Switch the [printer](device) on
Switch the [office](room) [printer](device) on
Switch the [colour scanner](device) on
Turn the [laser printer](device) on
Switch the [family room](room) [chiller](device) on
Switch the [basement](room) [humidifier](device) on
Turn the [office](room) [pc](device) on
Turn on the [laptop](device)
```



