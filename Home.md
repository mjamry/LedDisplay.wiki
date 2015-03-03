Welcome to the LedDisplay wiki!

Here you can find some details about whole project.<br>

* **Construction**
<br>Because of small dimension of the case whole project was splitted into two PCBs.
Responsibility of first PCB (smaller one) is to control LED matrix. Second contains MCU and peripherals like button, power connector and mini USB.

* **Schematics**
<br>Below you can see a schematics of matrix controller's board:
![matrix board](https://cloud.githubusercontent.com/assets/2781716/6470303/25099b28-c1e3-11e4-8951-4ca5880914ca.png)
<br>As you can see it is quite simple, contains 74HC164 register, LED matrix and few resistors (to limit LEDs current).

<br>On the next picture is main board's schematics:
![main board](https://cloud.githubusercontent.com/assets/2781716/6470302/2508c626-c1e3-11e4-9dfa-3ce5c74cc4f3.png)

<br>It is a little bit more complicated, because contains more elements such as MCU (ATiny2313), 74LS595 latch register, transistors needed to supply current to LEDs and so on.

* **PCBs**
<br>Here is a bottom layer (only one layer was needed) of matrix controller board. In final project each of three LED matrixes had such PCB.
![matrix pcb](https://cloud.githubusercontent.com/assets/2781716/6470305/250c37a2-c1e3-11e4-9b6a-bd15a92542fd.png)

<br>Next is a top layer of main board:
![main pcb top](https://cloud.githubusercontent.com/assets/2781716/6470306/250e1ef0-c1e3-11e4-9d60-94f96d7b4986.png)

<br>And the last one - bottom layer of the main board:
![main pcb bottom](https://cloud.githubusercontent.com/assets/2781716/6470304/250b8c58-c1e3-11e4-9793-d06021c3acea.png)

* **Program**
<br>Program is rather simple at the moment, and need a lot of improvements.

