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
Designate IPs inside 10.0.0.2 outside 50.0.0.1
```
R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1
```