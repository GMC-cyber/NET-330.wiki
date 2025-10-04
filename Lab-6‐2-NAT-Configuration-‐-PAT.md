Designate inside interface
```
R1(config)#interface fastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
```
Designate outside interface
```
R1(config)#interface serial 0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit
```
Designate an IP pool
```
R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```
Create an access list.
```
R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255
```
Assign pool and access rule to interface with nat statement
Overload = up to 64000 inside ips to a outside ip
```
R1(config)#ip nat inside source list 1 pool test overload
```
