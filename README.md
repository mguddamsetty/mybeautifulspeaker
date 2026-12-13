# Portable speaker

A portable speaker with an LM386 amplifier in a 3D printed enclosure. I made this largely for fun.

<img src="assets/assembly.png" width="52%" alt="Assembled speaker with a cream chevron grille and purple housing"> <img src="assets/exploded.png" width="46%" alt="Exploded view showing all five enclosure parts">

**9 V battery** · **8 Ω speaker** · **KiCad** · **Onshape**

[Materials](docs/materials.md) · [Circuit](#circuit) · [Protoboard](#protoboard-build) · [Custom PCB](#custom-pcb-build) · [Enclosure](#enclosure) · [Project PDF](docs/speaker.pdf)

[**Download the interactive assembly**](https://github.com/mguddamsetty/mybeautifulspeaker/raw/refs/heads/main/cad/viewer.zip) · Extract the archive and open `enclosure.html` in a browser. Drag to rotate, move the separation slider or hide individual parts.

## Materials

I built two versions of the same amplifier. The soldered protoboard fits inside the printed enclosure. The custom PCB uses a dedicated copper layout for the same signal and power paths.

[View the parts list and 27 sourcing links](docs/materials.md)

## Circuit

![LM386 schematic with power and audio paths](assets/schematic.svg)

Audio enters at J2 through C1. The volume control feeds pin 3 of the LM386. C3 connects the two gain pins, and C5 couples the output to the speaker at J3. The series branch formed by R1 and C4 runs from the amplifier output to ground.

J1 supplies 9 V. C2 connects across the battery input before SW1. D1 protects against reversed battery polarity.

[KiCad schematic](hardware/speaker.kicad_sch) · [Vector schematic](assets/schematic.svg)

## Protoboard build

<img src="assets/inside.jpg" width="48%" alt="Soldered board mounted on the right wall beside the battery and speaker"> <img src="assets/front.jpg" width="48%" alt="Completed speaker with the grille in place">

I mounted the board along the right wall to leave room for the driver magnet and battery. The volume control and power switch sit at the rear.

![Component positions on a half size protoboard](assets/placement.svg)

The diagram illustrates component placement. The photo obscures the solder joints, so these coordinates are approximate. The drawing omits jumpers and power rails.

## Custom PCB build

<img src="assets/layout.svg" width="68%" alt="Front copper on the custom PCB with component references and drilled pads">

I routed the amplifier on a 39.5 × 34 mm board and had it fabricated by OSH Park. The drawing shows all 56 front copper segments and the pads for 14 footprints. It comes directly from the KiCad layout.

| Connection | Function |
|:---|:---|
| J1 | Battery |
| J2 | Audio input |
| J3 | Speaker |
| SW1 | Power switch |

[KiCad board](hardware/speaker.kicad_pcb) · [Vector layout](assets/layout.svg)

## Enclosure

<img src="assets/grille.jpg" width="48%" alt="Removable grille above the driver opening"> <img src="assets/rear.jpg" width="48%" alt="Rear controls and audio cable">

The base and pillars support the front and rear walls. The grille seats in the front recess. The top cap lifts off so the rear wall can slide upward past the controls.

The viewer uses the five original STL meshes from Onshape. I aligned the lid and grille to their seats and applied the colors of the printed build. The original export positions are preserved in the STL archive.

[Original STL files](cad/assembly.zip) · [Interactive viewer](cad/viewer.zip)

**Mahatru Guddamsetty** · Electrical and mechanical design
