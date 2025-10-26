to use ospf You first need to get to the config terminal

```
en
```

```
config
```

Then enable ospf 

```
router ospf 1
```

Then for every network directly attached to this router 

```
network 10.27.1.0 0.0.0.7 area 0
```

inputting the appropriate
Network Ip address and subnet in inverted format