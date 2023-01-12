# Functional Breakdown

The SpoolScale is composed of 3 main components; the scale, the screen, and the controller.

The scale, which actually handles measuring the amount of filament on the printer, is accomplished using basic Wheatstone load cells and an HX711 amplifier. Only the HX711 is integrated into the SpoolScale, allowing the load cell style and quantity to be determined on a per-application basis. For instance, reference designs for desktop 3D printers may only require 1 1kg load cell, whereas larger machines may require multiple 10kg load cells.

The screen is what displays the filament weight. It is comprised of a 4-digit, 7+1 segment display. This display is then driven by a TM1616, offloading most of the work of controlling the screen from the resource-strapped microcontroller. The TM1616 also handles brightness control with constant-current control of the display.

The controller at the heart of the SpoolScale is an 8-bit AtTiny microcontroller. This low-cost, low-power microcontroller ties together the scale, the display driver, and the miscellaneous inputs/outputs, such as the settings keypad and the warning lights. The AtTiny can be programmed using a simple USB-TTL converter and the MegaTinyCore for Arduino. 

# Design Concepts

As mentioned above, one of the main goals of the SpoolScale was to be machine-agnostic. This meant designing the SpoolScale to somehow integrate in a standard way with any 3D printer. In addition, the system had to be designed to be compact and mostly self-contained, so that it could fit into any sized 3D printer. 

From the get-go, this was intended to be an open-source project. Keeping this in mind, I took steps to use widely-known hobbyist components. These had the added benefit of being well-documented and with open-source library support. I also originally planned to try and make the system hand-assemblable, although limitations from the chip shortage made that difficult. I am hoping to make future iterations easy to solder by hand, if so desired.

