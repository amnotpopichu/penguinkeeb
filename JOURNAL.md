---
title: "penguinkeeb"
author: "alh"
description: "a ble 65% keyboard"
created_at: "2026-08-1"
---
# Sept 3rd:
I have settled on a 15x5 layout for a 65 keyboard, similar to a current one I own. 
![alt_text](images/current.png)

So guess what -- im not very smart and didn't realize the nicenano was somehow ALREADY in my symbols list. so i changed it. why doesnt it still work? well no. apparently the nice nano has extra pins that I forgot about on my symbol, that I also happen to need. 
![alt_text](images/nicenanosch.png)
# Sept 1st: it begins

ok so ive had this dea for a whlie now and the idea is i wana build a 65? 60? % keyboard. i arleady have one thats custom, but i think it would be even cooler if i did the pcb myself (instead of shoving hotswap in it) cus assembleys boring. anyways, today i was scoping out the project. 

1. i figured out which mcu ima use!! i had used a xiao ble for my macropad and was going to do that until i realized it didn't have enough pins. from that i had a few options -- first being the xiao ble plus, which was a great option until i realized it had really small cassleated holes. i think i have a better chance of winning the lottery then getting that SMD'ed. after that i came across the nice!nano v2, which i found expesnive ($25 dollars). So i moved onto the SuperMini nRF52840. i actaully started looking for footprints, until i came across this github thread.
![alt_text](images/welp.png)
i dont know about you but id rather have my mcu not be made out of salvaged parts and play russian roulette with my parts!! 

after that debacle i realized it was best to just cough up the extra and pay for the nicenano. the reason why i want a nice nano, and not a rp2040, is for bluetooth support (BLE) + easy batt management which this thankfully solves. after that i realized there is somehow ZERO footprint or symbol online, until i realized it was based off something else. after importing it, i realized that it was missing 2 pins. i kid you NOT i spent maybe 10 minutes trying to figure out where the missing pins were, and how this even worked. 
![alt_text](images/worstdesignever.png)
now to be honest, it shoudlnt ahve taken me that long and im just tired (its late) but WHY did they put it up there. i genuinely kept trying to figure out how one of the pins was batt+ AND gnd at the same time. this isnt intuitive trust.

after allat i fixed the symbol to have the right amount of pins 
![alt_text](images/symbol.png)
i was then going to work on the footprint (and had started until i read)
```
Do not install sockets or post headers to the B+ or B- pins (top pin on each side)
If you need to use these pins with your PCB, RAW and GND are the respective equivalents to B+ and B-
```

welp! well now im just going to hope that i wont need to add those pins to my pcb and leave it alone (and hope the footprint matches up) and will check again later

anywyas checkout this elite crashout in my friends dms as i did everything in real time 
![alt_text](images/crashout.png)

**Total time spent: 1 hour**
