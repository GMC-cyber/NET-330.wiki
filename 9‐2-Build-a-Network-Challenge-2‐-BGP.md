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
network [NETWORK_ADDRESS] mask [subnet-mask]
```

to add add ospf table to bgp table

```
redistribute ospf 1 
```
