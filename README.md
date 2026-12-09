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
