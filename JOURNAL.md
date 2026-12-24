---
title: "Axis"
github: "https://github.com/Rishit-Jain-dev/Axis"
description: A robotic arm 3D printer
created_at: "2026-12-12"
---

---

## Stage 1: Research


### December 12th - 13th: Research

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

## Stage 2: CAD


### December 15th: CAD for Cycloidal Drive

After some more researching on cycloidal drives and reduction gearing, I found another option, Lotus Drives: the reason I still decided not to use these was that they were relatively unpopular within robotic arms, and there was little information online regarding them. 

After finalising my option, I started CADing my cycloidal drives, on a NEMA17 stepper motor. I particularly liked this model on [printables](https://www.printables.com/model/1352503-201-cycloidal-drive-for-nema-17/files), and decided to use that as a base.

I added improved pin radiuses and capability to attach bearings to the pins. I then compiled the bearings needed and added them to a 'to add' section of my BOM. I then finally made a cycloidal drive sub-assembly in Onshape where I assembled the drive using fastened and revolute mates.

<img width="347" height="337" alt="image" src="https://github.com/user-attachments/assets/d1c50aa2-4951-4965-8197-6429c1e20b2c" />

**Total time spent: 3.2h**

https://lapse.hackclub.com/timelapse/cwdtCJNqUxgR

---

### December 16th: CAD for Base

After the cycloidal drive sub-assembly was complete, I started CADing the base.

I decided to use a thin cylindrical base, with a wide bottom to keep the robot as stable as possible, in build, I plan to screw it down to a larger base in case it starts to tip over, so I added 5 M3 screw holes in a circular pattern

I added a bearing between the rotating bit and the base that sits still, to prevent too much friction between them. the bearing is currently press-fit, but I may change that.

<img width="241" height="331" src="https://github.com/user-attachments/assets/b30abee4-6617-43dc-b19d-9de42d15c4fc" />

<img width="342" height="318" src="https://github.com/user-attachments/assets/56f2956c-e408-4d66-96fe-ab10d807fce0" />

<img width="423" height="291" src="https://github.com/user-attachments/assets/91c66230-425c-44f0-9727-fd88d0d64700" />


**Total time spent: 2.5h**

[https://lapse.hackclub.com/timelapse/cwdtCJNqUxgR
](https://lapse.hackclub.com/timelapse/bNsfVlreCKdu)

---

### December 17th-18th: CAD for remaining joints

Now that the base was complete, I created the remaining arms, connected together with NEMA17 stepper motors.

This is where torque calculations were the most important, I used the same 20:1 cycloidal drive that I designed previously for the shoulder, and elbow joints, and connected the wrist via direct drive directly to the stepper's shaft, as it doesnt require too much torque.

I created the wrist to be easily hot swappable with magnets and screwholes, and a rotating joint. My total number of motors added up to 6! (7 if you include the bowden extruder)

<img width="483" height="340" alt="Screenshot 2026-12-18 214852" src="https://github.com/user-attachments/assets/11e0fd69-493f-4933-9f7f-9bd31311170c" />
<img width="490" height="368" alt="Screenshot 2026-12-18 214840" src="https://github.com/user-attachments/assets/4d220475-8607-4668-bcee-a8a8ae63bc7d" />
<img width="343" height="341" alt="Screenshot 2026-12-18 214828" src="https://github.com/user-attachments/assets/32eb3d94-2121-4a4b-8b68-fd6b5af373e7" />
<img width="583" height="334" alt="Screenshot 2026-12-18 214737" src="https://github.com/user-attachments/assets/40cec7dd-4c08-4544-95eb-c33b7b16d29f" />

**Total time spent: 3.5h**


https://lapse.hackclub.com/timelapse/vFpIndZzw98m

---

## Stage 3: BOM + Final design

---

### December 17th-18th: Bill of Materials

CAD is done, I'm almost ready to submit the project for funding!

I created the BOM in google sheets, and found part listings for each part needed. I found it hard to find reliable listings that were still cheap enough to keep a decent budget. Ultimately, I ended up with a total of $375 for the entire build, including $20 for ABS filament.

One of the problems was sourcing parts for the UK, as parts that cost 2 dollars in the US tend to cost about 2 pounds in the UK, which hurts alot with the current exhange rates.

<img width="1167" height="566" alt="image" src="https://github.com/user-attachments/assets/85cfa544-e67c-4dab-b3c4-91da915064d4" />

**Total time spent: 3.5h**

https://lapse.hackclub.com/timelapse/aDswcqpUhEW4

---

### December 23th-24th: 3D printing + render

I went back to my CAD to add the hotend assembly to the wrist. 

I decided to use the Ender 3 V2 hotend assembly. I chose to use a premade hotend assembly as I didn't want to trouble myself with extremely high temperatures (>300) and decently high voltage heaters (24v).

<img width="842" height="672" alt="Screenshot 2026-12-24 095643" src="https://github.com/user-attachments/assets/faa268de-a740-4d9d-a8b3-1c7e804e6a50" />

Then I added a plywood base to the CAD, to demonstrate more accurately what it would look like in real life. I also added the controller board and the Bowden extruder to the CAD. A bowden extruder just means that the filament is pushed into the hotend further away from the hotend, rather than right next to it, which would be direct drive. I chose a bowden extruder as it was faster and lighter, which is really needed for my extremely weak wrist assembly.

I'm using a 24V PSU as that is what the hotend uses, and also because its easier to use for stuff like NEMA17 motors and this specific control board.

<img width="1242" height="822" alt="Screenshot 2026-12-18 235852" src="https://github.com/user-attachments/assets/2f47c3dd-d395-4182-8c7e-773f2b11894b" />


> <img width="1672" height="941" alt="Robotic Arm 3D Printing Benchy" src="https://github.com/user-attachments/assets/37ed4ae3-f7f3-427b-b5cc-a25963e00d3c" />
> 
>
> (AI GENERATED) render of it printing a benchy
>


**Total time spent: 1.5h**

https://lapse.hackclub.com/timelapse/3QkrUelbe-OT
