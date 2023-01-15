# Welcome to the SpoolScale wiki!

_Note: Throughout the documentation for the SpoolScale, collapsible text sections are used to make things easy to navigate. Here is an example of one;_

<details>
    <summary>To open, click on me!</summary>

To close, just click the same spot again!

</details>

## Table of Contents

[Detailed Description](https://github.com/JimHeaney/spool-scale/wiki/Detailed-Description)

[Reference Designs](https://github.com/JimHeaney/spool-scale/wiki/Reference-Designs)

[User Manual](https://github.com/JimHeaney/spool-scale/wiki/User-Manual)

[Version Information](https://github.com/JimHeaney/spool-scale/wiki/Version-Information)

## General Overview

I was sick of trying to guess how much filament I had left on my 3D printer, so I designed a scale that integrates directly with the spool holder!

This is the SpoolScale, an open-source 3D printer accessory that allows you to monitor how much filament you have on your 3D printer. I've had this idea kicking around in my head since I built my first printer almost 10 years ago. Since then a lot of printers have started integrating protections to detect if you run out of filament mid-print, but mid-print spool swaps are still a pain, increase the risk of a print failure, and can result in a print partially in the wrong color. With the SpoolScale, you know how much filament is on your printer before you even start the print! The SpoolScale is compatible with every 3D printer. It can read any arrangement of Wheatstone bridge loadcells to measure filament weight, allowing it to be integrated into nearly any spool holder design. In addition to the Artillery Sidewinder design pictured above, I am working on reference designs for Monoprice, Prusa, and Ender 3D printers. The SpoolScale can be operated independently of the printer's electronics but you unlock much more functionality when you connect the SpoolScale to the 3D printer's motherboard.

If integrated with the 3D printer's electronics, the SpoolScale has two additional modes of operation. The first of these is a GPIO toggle, where you can use an M42 or similar G-code command to turn on and off the SpoolScale's screen as desired mid-print. I use this to turn off the screen as the printer is moving/printing, since the extra pull on the filament from the extruder makes the SpoolScale readings inaccurate. The end G-code then runs another M42 to turn it back on when the print is done. This same functionality can be used to selectively dim or flash the screen of the SpoolScale. For more advanced motherboards, the SpoolScale can be interfaced with as an i2C slave. This allows for much more functionality and even the integration of logic into the setup. Some examples of this include automatically setting the empty spool weight based on what material the file was sliced with, or flashing a warning on the printer's screen if there is not sufficient filament to start a print.

The SpoolScale has some other handy features as well. The first of these is a 1 amp sink output that will automatically trigger when the filament remaining drops below some critical value. This could, for example, be tied to a buzzer, LED indicator, or Arduino (although the i2C interface is more versatile for that last one) to act as a warning that a machine is low on filament. There is also 2 terminals to connect an optional resistive element to control the brightness of the screen. This can be a standard resistor to set a fixed brightness, a potentiometer to dim the screen as desired, or a photoresistor to automatically brighten the screen to make it easier to read when there is light is shining on it, or turn the display fully off if you turn off the lights in the room.

The SpoolScale can be fully configured and calibrated using just a single known weight (by default an empty spool). Settings can be configured on this version using DIP switches on the back, however I am also working on a 2nd revision that'll instead have an RJ11 port to connect an external keypadThis'd also allow for you to save presets, to quickly swap between spool styles.


## License
This project is licensed under the Creative Commons 4.0 Attribution-NonCommercial-ShareAlike. For more information, click [here](https://creativecommons.org/licenses/by-nc-sa/4.0/).

If you are interested in using this project under a different license (e.g. for commercial use), please contact me. 
