---
title: "penguinkeeb"
author: "alh"
description: "a ble 65% keyboard"
created_at: "2026-08-1"
---
# Dec 5th:
i genuinely wana cry
first off i was cadding until i realized there was an issue: i had no 3d model for my keyswitch hotswap part. fine. ill go look it up myself

i find out i was using the low profile switch--okay.
while looking at how the switches fit i learn two things
#1 my ENTIRE schematic was based on the low profile switch not the full size (yes they are different)
#2 all of my sockets were at the front not the back, and now i have to rewire EVERYTHING.

so i go and try to fix it (i use an keyboard placer based on a special file for layouts) and i genuienly deleted my orginial file that tells the placer where to put my keys.


my keybaord layot editor also does NOT have 65% as a preset so time to start all over!!!

ok luckily i didnt have to start all over and just fixed hte 60% layout to match

![alt_text](images/overlap.png)

you cant make this up
all of it is wrong after i spent almost another half an hour routing because the stupid software overlapped the diode and the pads and i didnt check until i was done
im sleeping i give up ive routed a bit

![alt_text](images/ahhalmostalmostalmost.png)
**Total time spent: 2 hours**


# Dec 4th:
so i forgot to journal for the 3 different times i decided i was going to reroute my keyboard (telling myself i would journal) so am not claming time for that. Long story short i moved stuff around a lot, moved the on off switch around a few times, and then ocasionally forgot that i needed mounting holes. Also swapped the switched for something smaller.
[new switch](https://www.lcsc.com/product-detail/C393937.html?s_z=n_q_C393937&globalKeyword=C393937)

also removed silkscreen to make it more clean 
![alt_text](images/routed.png)

**Total time spent: 0.5 hours**

# Sept 4th:
Annotated an image of my keyboard to plan out the matrix layout
![alt_text](images/annotated.png)
after doing matrix wiring (removing gaps and whatnot) i realized i need a switch because otherwise i cant turn the keyboard off (which causes battery drain)
[switch from lcsc](https://www.lcsc.com/product-detail/C2884779.html?spm=wm.fly.bg.23.stp&lcsc_vid=RVQLVgZQFVALAVwDRwRbBlBUEVkMAwdfRVkMBQFRQVIxVlNeT1RYVl1TTlRYXjsOAxUeFF5JWBYZEEoKFBINSQcJGk4eFQsCAgIaSgADAwAHC0slQFVdVlRTTk8GEwkK)
issue 1. leo can't do keys and messed up some stuff (i missed a few connections that i fixed with erc)
issue 2. i forgot to add a key (i made my shift key too large and then it doesn't fit)
issue 3. my things weren't numbered right so i had to reannotate them
issue 4. my switches were u and then so was my mcu
issue 5. my switch was somehow sw_push instead of the other "u" prefix

**Total time spent: 2 hours**

# Sept 3rd:
I have settled on a 15x5 layout for a 65 keyboard, similar to a current one I own. 
![alt_text](images/current.png)

So guess what -- im not very smart and didn't realize the nicenano was somehow ALREADY in my symbols list. so i changed it. why doesnt it still work? well no. apparently the nice nano has extra pins that I forgot about on my symbol, that I also happen to need. 
![alt_text](images/nicenanosch.png)

From that, I started on my matrix layout, which I will need to delete and add stabilzers and what not (i still havnet decided about rgb/backlighting but likely not but i should decide soon)

**Total time spent: 0.5 hours**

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
