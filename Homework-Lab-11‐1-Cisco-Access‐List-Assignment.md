# ACL

```
en
```

```
config
```

```
ip access-list standard STND-1
```

```
deny 192.168.11.0 0.0.0.255
```

```
permit any
```

```
ex
```

```
interface serial 0/0/0
```

```
ip access-group STND-1 in
```

```
ex
```

```
ex
```

# Extended ACL

```
en
```

```
config
```

```
ip access-list extended EXTEND-1
```

```
deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
```

```
permit ip any any
```

```
ex
```

```
interface serial 0/0/0
```

```
ip access-group EXTEND-1 out
```

```
ex
```

```
ex
```




