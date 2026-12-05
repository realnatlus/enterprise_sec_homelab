# Storage Health Checkup


## Init

Now that I have access to the iDRAC platform, I need to check if the hardware I got is actually usable and in workable condition. So there are a few values I will want to check


## Checklist

- Check if the drives are in Hardware RAID, or HBA mode
- Check SMART Values


### Navigating iDRAC Platform

The iDRAC platform was interesting, lots of information was provided on the health and working state of the server as of current




#### Checking Storage
After navigating to the _Storage_ section of the iDRAC platform page,  We are immediately able to see some preliminary summarized information on the status of the current storage setup
<img width="1835" height="312" alt="image" src="https://github.com/user-attachments/assets/05b3d719-e365-4af6-ae71-17da2abeef33" />

Seeing that Non-Raid is outlined for all three disks points to the fact that the controller is in HBA mod, and that we are operating with Non-Hardware configured disk drives.


This gives us flexibility, as we are able to view and interact with each disk separately, however we will also need to configure RAID ourselves if that is our choice to do so. 


Seeing that each corresponding disk had the properly recorded amount of allocated space also tells me I wasn't scammed when it came to the actual size of these disks as well, so this is also generally a pretty good sign


### Diving Deeper


At this point, we are able to see that the general health info diplayed by the iDRAC platform on the server shows that I am working with some relatively healthy drives, that are operating effectively and are not Hardware-Raid configured just like I wanted. All of these are generally pretty good signs, however I want to dig deeper to get some additional info on these drives. 

To do so I will need to see the SMART value of each individual disk.


### Checking SMART values

#### What are SMART values?

Smart values are the hardware recorded information on the health and status, as well as overall identifier information on the working state of a storage device (more specifically in HDDs and SSDs). They contain info like the amount of seconds of use each drive has (so how long each has been used for), as well as values in both percentage and raw format on teh amount of remaining life, any read error rates, or additionally relevant information on the wear and tear of these disks


To access these values, I will need some sort of OS with an application or package manager that actually looks at this information, since it isn't available on the iDRAC platform. 

Thankfully, iDRAC provides a Virtual Console, where I am able to virtually load an image and boot a live version of whatever linux distro I prefer. 
(A live distro is a non-permanently inteded version of a normal distro that is designed to run without needing to actually be usb-booted or installed onto a host machine. This makes it useful as it can be used as a quick and temporary measure to access an OS if needed)

I chose to boot in an Ubuntu live distro onto the iDRAC Virtual Media 

<img width="723" height="515" alt="image" src="https://github.com/user-attachments/assets/7d55bb5d-9ae6-4ce6-94c8-5d79eabb30b5" />

Here I am easily able to access the terminal and begin installing smartmontools to identify the smart info of the disks

| Drive | Observation | Interpretation |
|---|---|---|
| Intel SSD | 100% reported endurance | Encouraging, not a complete health guarantee |
| Intel SSD | ~72,425 power-on hours | Extensive operating history |
| HGST HDDs | ~4 years of reported power-on time each | Usage history, not remaining lifespan |
| All three | No predictive failure reported | No current threshold-level failure indication |


This is an overview of the details that I found relevant when looking through them.

