setting up bgp 

```
en
```

```
Config
```

```
router bgp [AS_NUMBER]
```

to add a neighbor

```
neighbor [IP_ADDRESS] remote-as [REMOTE_AS_NUMBER]
```

to add a network to advertise

```
network [NETWORK_ADDRESS] mask 255.255.255.252
```

to add add ospf table to bgp table

```
redistribute ospf 1 
```
