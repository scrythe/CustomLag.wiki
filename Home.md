Welcome to the CustomLag wiki!

## Lag command

```mcfunction
/lag
```

Control how much lag is added to a player. <br> All send and receive packets are
delayed each by half of the latency value. Lag can be set and removed:

### Set command

```mcfunction
/lag set <player> <latency>
```

Set lag latency value for player(s). <br> (including offline players, will be
applied after joining automatically).

### Remove command

```mcfunction
/lag remove <player>
```

Remove lag for player(s).

## Customlag command

```mcfunction
/customlag
```

Make additional/advanced changes to config, resetting values etc. these include:

### Config command

```mcfunction
/customlag config
```

Configure additional options. <br> Go to
[Customlag config command](#customlag-config-command) fore more info.

### PlayerLag command

```mcfunction
/customlag playerLag
```

Set the extra lag of a player. <br> This is the same as the
[Lag command](#lag-command).