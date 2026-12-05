# Storage Health Checkup


## Init

This started with identifying that it wasn't the most optimal or smart idea at all to purchase refurbished 4TB SAS drives for suspiciously cheap. 

So I needed to get an understanding on whether I had workable drives, or if my money went down the drain.


## Starting the server

- First batch of new info, Servers have TWO PSU ports. 


This is referred to as a Dual PSU system, and it's done following the philosophy of redundancy in order to mitigate risk of powering issues. Essentially, we have two PSUs to allow the server to continue operating (albeit sub-optimally) in case a single PSU fails, this allows for time to back-up files, or get the PSU working again and prevent damage from instantly occuring. 


So after finding another PSU cable, I was able to get the server properly running with both PSUs operating. 



## Immediate Issues

So immediately I run into the problem of again being ill-informed, and in hindsight more research into what I was buying would have been the smarter move. 

I learned that the server I bought does not have an HDMI or Display Port cable, but a VGA slot instead, which is the heuristic for most of these types of server towers. 

- Issue No. 1: I don't have a VGA Cable or a converter available
- Issue No. 2: A new VGA cable is like 40$ 



Fuelled by the desire to not have to spend any more money, I look up online for solutions on how to run this headless. 


## Baby Steps

After doing some research, I found that my server, being a Dell Tower has a beautiful something known as the Integrated Dell Remote Access Controller: iDRAC


iDRAC is a management platform provided by Dell to inspect and review the hardware smoothen the initial boot process of a Dell Server system. 


Equipped with this knowledge, I promptly found the iDRAC port on the tower (which was an RJ45 Port) and connected it to my PC.


## Issue No. 2

After connecting the IDRAC port to my pc, I ran into the issue of needing to know what the iDRAC IP address was on the server in order to access the platform. Having connected to a windows PC, I move to the powershell and use `Get-NetIPInterface` in order to see the connections available. 

<img width="1011" height="159" alt="ipInterface" src="https://github.com/user-attachments/assets/c54f570f-9842-4ca0-9bdc-834422047bff" />

As I only have a single cable, obviously the one entry was the Ethernet Connection made to the Server. 

Unfortunately, attempting to connect to the showcased IP didn't seem to work. I couldn't find the correct IP to run on my browser to access the iDRAC platform menu. 


### Troubleshooting

What I do is first run `Win+R` and open the `ncpa.cpl` menu to get a view on my current network connections.

<img width="767" height="705" alt="image" src="https://github.com/user-attachments/assets/c8498bbb-c2dc-462a-8d2d-085dce49ccb4" />

Through this menu, I tried to assign a static IP address instead of using DHCP, as I believed the issue to be an error in accessing the correct IP address

<img width="389" height="442" alt="assign static" src="https://github.com/user-attachments/assets/0314eba1-b16b-4694-b069-21a6bbf6fd4a" />

However even when trying to access the platform through this static IP, it wouldn't work.. So I figured I need to do the displeasing act of connecting the server directly to my ONT and trying to access the platform through that assigned IP.

And that boring display was what actually got it to work.
<img width="895" height="1108" alt="image" src="https://github.com/user-attachments/assets/af1fc218-9d0b-473c-aa7d-cb96781a7ed8" />






