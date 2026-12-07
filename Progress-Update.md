# ActiveRobot — Progress Update

TimbreWorks · updated 7 December 2026. From a single muscle-wire limb to a distributed, biomimetic multi-limb body.

**[View the live slideshow](https://strawbot.github.io/ActiveRobot/progress-deck/)**: arrow keys or click to move through it, with the limb video playing on slide 7. Or try the **[Gait Lab](https://strawbot.github.io/ActiveRobot/gait-lab/)** simulation.

**New since the last update:** slides 31–43 cover factory programming and the two-stage loader, self-tuning Limb Bus edge timing (300 kbaud on the same circuit), touch tones, voice, LED signalling, and the RC car platform and its board.

## Slides

1. [ActiveRobot](#slide-1)
2. [A muscle that feels its own actuation, usage, condition and pain — and remembers it.](#slide-2)
3. [Strawbotics began with a motorless limb](#slide-3)
4. [Eleven steps to a modular limb](#slide-4)
5. [A limb that works, and something to drive it](#slide-5)
6. [A reliable analog current loop](#slide-6)
7. [A four-muscle limb, full movement](#slide-7)
8. [A rectangular body for four limbs](#slide-8)
9. [The first working analog body board](#slide-9)
10. [Four limbs built, and a shared segment broke it](#slide-10)
11. [Modular limbs, still one central board](#slide-11)
12. [One body: quadruped, hexapod or animal](#slide-12)
13. [Limb Bus, 2 wires from body to limb segments](#slide-13)
14. [Modular segments open new body plans](#slide-14)
15. [Same control loop, digital parts](#slide-15)
16. [Phase transition detection](#slide-16)
17. [Muscle safety](#slide-17)
18. [Two wires per limb carry power and comms](#slide-18)
19. [Two early boards, designed in KiCad](#slide-19)
20. [The protocol is specified to the byte](#slide-20)
21. [Volts down the bus, current back up](#slide-21)
22. [Two switches shape the bus](#slide-22)
23. [Reflashing a node takes about half a second](#slide-23)
24. [The full node app fits on the limb micro](#slide-24)
25. [Where the bench stands](#slide-25)
26. [Immediate Agenda](#slide-26)
27. [TimbreOS, one shared layer, nine board ports](#slide-27)
28. [A command line in every node](#slide-28)
29. [Muscle-level software](#slide-29)
30. [Gait Lab: the quadruped in a browser](#slide-30)
31. [Two weeks of progress, in eight steps](#slide-31)
32. [Blank boards program themselves over the bus](#slide-32)
33. [A tiny RAM loader makes it 4½× faster and checked](#slide-33)
34. [The bus rises fast but falls late](#slide-34)
35. [At 300 kbaud nothing gets through](#slide-35)
36. [Why a late edge can still be read](#slide-36)
37. [Move the falling edge early, and 300 kbaud works](#slide-37)
38. [The bus tunes its own timing](#slide-38)
39. [The body controller hears touch tones](#slide-39)
40. [The groundwork for spoken commands](#slide-40)
41. [One LED shows what the robot heard](#slide-41)
42. [An RC car carries the body controller today](#slide-42)
43. [A two-layer board that drops into the car](#slide-43)
44. [Building robots one piece at a time](#slide-44)
45. [Updates to follow...](#slide-45)
46. [Five domains](#slide-46)

<a id="slide-1"></a>
### 1. ActiveRobot

![Slide 1: ActiveRobot](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-01.jpg)

---

<a id="slide-2"></a>
### 2. A muscle that feels its own actuation, usage, condition and pain — and remembers it.

![Slide 2: A muscle that feels its own actuation, usage, condition and pain — and remembers it.](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-02.jpg)

---

<a id="slide-3"></a>
### 3. Strawbotics began with a motorless limb

![Slide 3: Strawbotics began with a motorless limb](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-03.jpg)

---

<a id="slide-4"></a>
### 4. Eleven steps to a modular limb

![Slide 4: Eleven steps to a modular limb](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-04.jpg)

---

<a id="slide-5"></a>
### 5. A limb that works, and something to drive it

![Slide 5: A limb that works, and something to drive it](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-05.jpg)

---

<a id="slide-6"></a>
### 6. A reliable analog current loop

![Slide 6: A reliable analog current loop](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-06.jpg)

---

<a id="slide-7"></a>
### 7. A four-muscle limb, full movement

![Slide 7: A four-muscle limb, full movement](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-07.jpg)

▶ **[Watch the four-muscle limb video](https://strawbot.github.io/ActiveRobot/progress-deck/media/limb4.mp4)**

---

<a id="slide-8"></a>
### 8. A rectangular body for four limbs

![Slide 8: A rectangular body for four limbs](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-08.jpg)

---

<a id="slide-9"></a>
### 9. The first working analog body board

![Slide 9: The first working analog body board](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-09.jpg)

---

<a id="slide-10"></a>
### 10. Four limbs built, and a shared segment broke it

![Slide 10: Four limbs built, and a shared segment broke it](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-10.jpg)

---

<a id="slide-11"></a>
### 11. Modular limbs, still one central board

![Slide 11: Modular limbs, still one central board](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-11.jpg)

---

<a id="slide-12"></a>
### 12. One body: quadruped, hexapod or animal

![Slide 12: One body: quadruped, hexapod or animal](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-12.jpg)

---

<a id="slide-13"></a>
### 13. Limb Bus, 2 wires from body to limb segments

![Slide 13: Limb Bus, 2 wires from body to limb segments](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-13.jpg)

---

<a id="slide-14"></a>
### 14. Modular segments open new body plans

![Slide 14: Modular segments open new body plans](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-14.jpg)

---

<a id="slide-15"></a>
### 15. Same control loop, digital parts

![Slide 15: Same control loop, digital parts](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-15.jpg)

---

<a id="slide-16"></a>
### 16. Phase transition detection

![Slide 16: Phase transition detection](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-16.jpg)

---

<a id="slide-17"></a>
### 17. Muscle safety

![Slide 17: Muscle safety](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-17.jpg)

---

<a id="slide-18"></a>
### 18. Two wires per limb carry power and comms

![Slide 18: Two wires per limb carry power and comms](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-18.jpg)

---

<a id="slide-19"></a>
### 19. Two early boards, designed in KiCad

![Slide 19: Two early boards, designed in KiCad](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-19.jpg)

---

<a id="slide-20"></a>
### 20. The protocol is specified to the byte

![Slide 20: The protocol is specified to the byte](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-20.jpg)

---

<a id="slide-21"></a>
### 21. Volts down the bus, current back up

![Slide 21: Volts down the bus, current back up](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-21.jpg)

---

<a id="slide-22"></a>
### 22. Two switches shape the bus

![Slide 22: Two switches shape the bus](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-22.jpg)

---

<a id="slide-23"></a>
### 23. Reflashing a node takes about half a second

![Slide 23: Reflashing a node takes about half a second](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-23.jpg)

---

<a id="slide-24"></a>
### 24. The full node app fits on the limb micro

![Slide 24: The full node app fits on the limb micro](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-24.jpg)

---

<a id="slide-25"></a>
### 25. Where the bench stands

![Slide 25: Where the bench stands](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-25.jpg)

---

<a id="slide-26"></a>
### 26. Immediate Agenda

![Slide 26: Immediate Agenda](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-26.jpg)

---

<a id="slide-27"></a>
### 27. TimbreOS, one shared layer, nine board ports

![Slide 27: TimbreOS, one shared layer, nine board ports](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-27.jpg)

---

<a id="slide-28"></a>
### 28. A command line in every node

![Slide 28: A command line in every node](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-28.jpg)

---

<a id="slide-29"></a>
### 29. Muscle-level software

![Slide 29: Muscle-level software](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-29.jpg)

---

<a id="slide-30"></a>
### 30. Gait Lab: the quadruped in a browser

![Slide 30: Gait Lab: the quadruped in a browser](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-30.jpg)

▶ **[Try the Gait Lab in your browser](https://strawbot.github.io/ActiveRobot/gait-lab/)**

---

<a id="slide-31"></a>
### 31. Two weeks of progress, in eight steps

![Slide 31: Two weeks of progress, in eight steps](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-31.jpg)

---

<a id="slide-32"></a>
### 32. Blank boards program themselves over the bus

![Slide 32: Blank boards program themselves over the bus](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-32.jpg)

---

<a id="slide-33"></a>
### 33. A tiny RAM loader makes it 4½× faster and checked

![Slide 33: A tiny RAM loader makes it 4½× faster and checked](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-33.jpg)

---

<a id="slide-34"></a>
### 34. The bus rises fast but falls late

![Slide 34: The bus rises fast but falls late](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-34.jpg)

---

<a id="slide-35"></a>
### 35. At 300 kbaud nothing gets through

![Slide 35: At 300 kbaud nothing gets through](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-35.jpg)

---

<a id="slide-36"></a>
### 36. Why a late edge can still be read

![Slide 36: Why a late edge can still be read](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-36.jpg)

---

<a id="slide-37"></a>
### 37. Move the falling edge early, and 300 kbaud works

![Slide 37: Move the falling edge early, and 300 kbaud works](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-37.jpg)

---

<a id="slide-38"></a>
### 38. The bus tunes its own timing

![Slide 38: The bus tunes its own timing](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-38.jpg)

---

<a id="slide-39"></a>
### 39. The body controller hears touch tones

![Slide 39: The body controller hears touch tones](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-39.jpg)

---

<a id="slide-40"></a>
### 40. The groundwork for spoken commands

![Slide 40: The groundwork for spoken commands](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-40.jpg)

---

<a id="slide-41"></a>
### 41. One LED shows what the robot heard

![Slide 41: One LED shows what the robot heard](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-41.jpg)

---

<a id="slide-42"></a>
### 42. An RC car carries the body controller today

![Slide 42: An RC car carries the body controller today](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-42.jpg)

---

<a id="slide-43"></a>
### 43. A two-layer board that drops into the car

![Slide 43: A two-layer board that drops into the car](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-43.jpg)

---

<a id="slide-44"></a>
### 44. Building robots one piece at a time

![Slide 44: Building robots one piece at a time](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-44.jpg)

---

<a id="slide-45"></a>
### 45. Updates to follow...

![Slide 45: Updates to follow...](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-45.jpg)

---

<a id="slide-46"></a>
### 46. Five domains

![Slide 46: Five domains](https://raw.githubusercontent.com/wiki/strawbot/ActiveRobot/images/slide-46.jpg)

---
