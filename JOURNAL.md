---
title: "Axis"
github: "https://github.com/Rishit-Jain-dev/Axis"
description: A robotic arm 3D printer
created_at: "2026-12-12"
---

---

### December 12th - 13th: Initial Research

I researched 3D printers, decided on what I would make, a robotic arm printer. I then made a mind-map of 2 online open-source projects that were similar to what I wanted to make.

I ended up finding [Thor](http://thor.angel-lm.com/), and Arnold MK, both were very useful to my printer.

I chose to make a 6 axis robotic arm to maximise movement capabilities, and the upgradibility. It will use NEMA17 stepper motors, with a cyclodial drive, which I discovered from the Arnold MK, to convert speed into torque.

For a reduction drive, I had 3 main options, each of which I 3D printed and tested

- Planetary Gears (didn't choose as they were finicky and had too much play for a very accurate printer)
- Harmonic Drive (didn't choose as it was hard to assemble and model)
- Cyclodial Drive (my choice. it was the most used for robotic arms, had alot of written work done on it and many different reduction options, as well as many freely available CAD models)

<img width="898" height="480" alt="image" src="https://github.com/user-attachments/assets/a8bb3150-61ae-49eb-9e28-84d823d0a389" />


**Total time spent: 8.5h**

https://lapse.hackclub.com/timelapse/Eh5YmG-feINK

---

### December 15th: CAD for Cycloidal Drive

After some more researching on cycloidal drives and reduction gearing, I found another option, Lotus Drives: the reason I still decided not to use these was that they were relatively unpopular within robotic arms, and there was little information online regarding them. 

After finalising my option, I started CADing my cycloidal drives, on a NEMA17 stepper motor. I particularly liked this model on [printables](https://www.printables.com/model/1352503-201-cycloidal-drive-for-nema-17/files), and decided to use that as a base.

I added improved pin radiuses and capability to attach bearings to the pins. I then compiled the bearings needed and added them to a 'to add' section of my BOM. I then finally made a cycloidal drive sub-assembly in Onshape where I assembled the drive using fastened and revolute mates.

<img width="854" height="837" alt="image" src="https://github.com/user-attachments/assets/d1c50aa2-4951-4965-8197-6429c1e20b2c" />

**Total time spent: 3.2h**

https://lapse.hackclub.com/timelapse/cwdtCJNqUxgR

---
