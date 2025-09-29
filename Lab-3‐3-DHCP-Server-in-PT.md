How to create pools
Each dhcp pool it's created by filling out the following form and pressing save in the Services/dhcp menu 
<img width="466" height="333" alt="image" src="https://github.com/user-attachments/assets/16a3b878-5ace-4b5f-b102-91bebd6ec33c" />

This is an example of a completed table is from lab 5-1
<img width="826" height="397" alt="image" src="https://github.com/user-attachments/assets/2ff9c1fa-fa55-432f-a721-b084fcfc4097" />

Working with serverPool
The server pool is the default address pool that is enabled whenever the service is enabled it cannot be deleted, but it can be modified

Assigning ip helper addresses
The helper addresses provide a forwarding address for all dhcp requests through a particular interface(Port or vlan).

```
Switch(config)#interface vlan 2
Switch(config-if)#ip helper-address 10.0.6.2
```