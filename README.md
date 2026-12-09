# LEDDisplay
This LED Display will be using a LED Matrix to work as signage that scrolls through text that is given.

<img width="971" height="630" alt="Screenshot 2026-10-31 224142" src="https://github.com/user-attachments/assets/5deadad1-4f42-4139-a292-f09f97d60ff5" />

The design I have built here is the is simply the microcontroller section. This makes sure that the microcontroller can communicate with the LED Matrix correctly, such as providing the correct logical high with more than 3.5 volts in the LED Matrix and 3.3v in the XIAO.

# Schematic

<img width="1207" height="816" alt="image" src="https://github.com/user-attachments/assets/c319d3d7-859d-42d2-89da-9f5116be6464" />

# PCB

<img width="978" height="653" alt="Screenshot 2026-10-31 223944" src="https://github.com/user-attachments/assets/9b377b3a-c625-41fd-aaf8-6c0764f52ad9" />

The control is not doing very much but the program will allow this to be able to display signs etc.

# How it works

There are two sections to this project, the micro controller (Which controls the input) and the LED Matrix module (MAX7219 module) (Which controls the output)

The issue weith connecting a microcontroller directly is that there firstly the power requirements will not be met, and secondly the logical high will be too low from the microcontrller (micro controller 3.3v, I need 3.5v)

Description is up above for both of these:

The connection then allows the microcontroller to communicate with the MAX7219 Module using the DIN, CLK and CS.

I add these connections as well as GND and +5v via a set of female connection in a 5 pin connector.

# How to solve the issue of a logical high:

<img width="732" height="687" alt="image" src="https://github.com/user-attachments/assets/c3e346e3-2e79-4988-9074-92ed783f3b9b" />

In order to allow the system to have a logical high of 3.5v, we can simply add a level shifter. A level shifter increases the voltage supplied from 3.3v to 3.5v.

In this situation I have used a 74AHCT125 to apply this change in voltage.

# Power Issues:

<img width="560" height="650" alt="image" src="https://github.com/user-attachments/assets/88893f5f-a5c5-4d80-90a5-918376108c6f" />

Next thing I needed to look at was power issues. For the system, if I were to try use a very high brightness, the system would fail and the brightness would be higher than I would be able to supply. However, as I was not planning to use exceedingly high voltage, and I was not planning anything too bright, only something gimmicky I would not need to supply this power.

Thus, I did not worry about this power as this would only act as a minor decoration. (I will only use the +5v)

Regardless, to account for the high power outage, I needed to have thicker routes to allow this

# Decoupling capacitors:

What are the purpose of the decoupling capacitors next to the MAX7219 Module connection?:

Decoupling capacitors generally are added to prevent voltage dips. Capacitors store energy via an electric field while current runs in the correct direction. When this current changes direction, the stored up energy is released which prevents dips in voltage:

<img width="538" height="171" alt="image" src="https://github.com/user-attachments/assets/14319d67-70d5-4e08-8000-692c65455a24" />

These also keep voltage steady and prevent the interference of noise.

# Programming:

The task i wanted to do in this instance was to write some basic letters and display them accross the screen like a hair salon with moving letters:

<img width="894" height="535" alt="image" src="https://github.com/user-attachments/assets/26635d09-f094-40df-bf78-caacbf06c5fb" />

Something like this but much smaller and used more as a household decorative piece rather than sign.

I will try to test the letters and their looks more properly when I get them but for now I have programmed the letter A just to get all the program up to scratch which should look like this:


Display of character A in terms of highs and lows (0, 1):
0,1,1,1,1,1,1,0
0,1,1,0,0,1,1,0
0,1,1,0,0,1,1,0
0,1,1,0,0,1,1,0
0,1,1,0,0,1,1,0
1,1,1,1,1,1,1,1
1,1,0,0,0,0,1,1
1,1,0,0,0,0,1,1

Display in terms od hashtags:
  ####
 ##  ##
 ##  ##
 ##  ##
 ######
 ##  ##
 ##  ##
 ##  ##

 Or something along those lines.

 # The code:

 As an abstraction, what I am doing on this lower level is storing my character as a grid of rows inside one of a list valled letterA:

 <img width="455" height="315" alt="image" src="https://github.com/user-attachments/assets/56a195c0-43f5-44da-9772-a9fb58fe5110" />

I then go through each of the elements in the list and turn them on one by one: (I do this using a for loop):

<img width="406" height="402" alt="image" src="https://github.com/user-attachments/assets/38ff3670-3bd1-49c3-9d76-65c813e1cc40" />

I also "wake up" or ready my LED matrix as well.

The next thing I plan to do is set a bunch of letters, and using text input show each letter one after another with each for one second using:

delay(1000)

and then display the whole word, but I will get to doing that with the actual components to see what looks best.
