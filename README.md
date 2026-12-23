# Snail Mail

A snail-shaped LED trinket, designed as a birthday gift.

<!-- PHOTO: a picture of the real, assembled hardware belongs here, above the render. -->
![Snail PCB, front and back](images/boards.png)
<sub>Unpopulated board layouts, rendered from the Altium files in this repo.</sub>

- **The snail** is drawn in exposed copper, with three LEDs in its body.
- **The board outline** is a snail too, with the eye stalks cut into the edge.
- **Inside:** an STM32G031 in an 8-pin package runs an LED driver (IS31FL3193) that can fade each light on its own.
- **Power:** one CR2032 coin cell on the back.

[Schematic (PDF)](Snail/Snail-SCH_%2801%29.pdf) · [Altium source and BOM](Snail)
