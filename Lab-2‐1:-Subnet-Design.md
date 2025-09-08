The first thing that I had to do for this lab was to add the vlans back to the east edge, two west edge one and west two switches i did this in the vlan database management pain within the config tab.

The next step was to add, IP. Addresses for all of the computers this was done through the config tab again then the settings subpage, for the default gateway and the fast ether, zero submenu, for the ip address and the subnet mask 

The next thing I did was assign the vlans ports on each one of the switches i did this through the conflict pain by selecting the ethernet port, they wanted to change and then changing its vLan in the drop down menu. 

I then connected all of the computers to appropriate switch ports at this point tested the connections between
The computers that are in the same vlan, on the same switch and the connections worked

The next thing to do was to configure trucking i did this on each edge switches fe0/1 port by going to its configt pain and in the drop time menu, selecting trunk i then did this for
The first and second ports on each of the core switches  and connected the edge switches to the core switches with crossover cables i then changed the first gigabit port on each of the core switches to trunk ports and connected them with a a standard cable ( gigabit does not necessarily require a crossover cable, but it, will also work with one) 

At this point I checked inter switch  connectivity and all computers within the same vlan, could communicate 

The next step was to connect the vLans via routing this was set up on the east core switch, which is a layer 3 switch. I did this by executing the following commands 

To turn on routing, I used "ip routing" this was done once at the beginning

And then for every vlan 
"Interface vlan 1x0"
This command selects the vlan to be modified 
"Ip address 10.27.xx.x 255.255.xxx.xxx" 
This command gives the network address
And subnet mask for the interface
"exit" 
To get out of the current vlan to go into the next