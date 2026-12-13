<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header_dark.svg">
  <img src="assets/header.svg" width="100%" alt="Portable speaker. Mahatru Guddamsetty, University of California, San Diego. A 9 V speaker with an LM386 amplifier and a 3D printed enclosure.">
</picture>

[Materials](docs/materials.md) &nbsp;·&nbsp; [Amplifier circuit](#amplifier-circuit) &nbsp;·&nbsp; [Protoboard](#protoboard-implementation) &nbsp;·&nbsp; [Custom PCB](#custom-pcb-implementation) &nbsp;·&nbsp; [Enclosure](#enclosure) &nbsp;·&nbsp; [Project PDF](docs/speaker.pdf)

<img src="assets/assembly.png" width="52%" alt="Assembled speaker with a cream chevron grille and purple housing"> <img src="assets/exploded.png" width="46%" alt="Exploded view showing all five enclosure parts">

[**Open interactive 3D viewer**](cad/speaker.stl) &nbsp;·&nbsp; [Download the color viewer](https://github.com/mguddamsetty/mybeautifulspeaker/raw/refs/heads/main/cad/viewer.zip)
<br><sub>Rotate the assembly directly on GitHub. To separate or hide parts, extract the color viewer and open <code>enclosure.html</code> in a browser.</sub>

I made this largely for fun.

| | Protoboard implementation | Custom PCB implementation |
|:---|:---|:---|
| Board | Adafruit half size Perma Proto | 39.5 × 34 mm, fabricated by OSH Park |
| Construction | Hand placed and soldered | Routed in KiCad, 56 front copper segments |
| Volume control | 10 kΩ panel potentiometer | 10 kΩ Bourns 3386C trimmer option |
| Panel connections | Hookup wire to the battery, switch, jack and driver | 2.54 mm socket footprints for J1, J2, J3 and SW1 |
| Documentation | Photographs and an illustrative placement drawing | KiCad schematic and layout, plotted from source |

## Materials

[View the parts list and 27 sourcing links](docs/materials.md)

<a name="circuit"></a>
## Amplifier circuit

The electrical design shared by both builds, drawn without connectors or footprints.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/schematic_dark.svg">
  <img src="assets/schematic.svg" width="100%" alt="Amplifier circuit. The 9 V battery BT1 feeds SW1 and D1 to pin 6 of the LM386. The audio input passes C1 and the volume control RV1 to pin 3. Pin 5 drives the loudspeaker LS1 through C5.">
</picture>

The audio input passes through C1 to the volume control RV1, whose wiper feeds pin 3 of the LM386. C3 connects the two gain pins, and C6 bypasses pin 7. C5 couples the output at pin 5 to the 8 Ω loudspeaker LS1. The series branch formed by R1 and C4 runs from the amplifier output to ground.

The 9 V battery BT1 feeds SW1. C2 connects across the battery before the switch. D1 protects against reversed battery polarity and supplies pin 6.

[Vector circuit](assets/schematic.svg)

<a name="protoboard-build"></a>
## Protoboard implementation

<img src="assets/inside.jpg" width="48%" alt="Soldered board mounted on the right wall beside the battery and speaker"> <img src="assets/front.jpg" width="48%" alt="Completed speaker with the grille in place">

I mounted the board along the right wall to leave room for the driver magnet and battery. The volume control and power switch sit at the rear.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/placement_dark.svg">
  <img src="assets/placement.svg" width="100%" alt="Illustrative component placement on a half size protoboard. The LM386 straddles the center channel at columns 14 to 17.">
</picture>

The photograph shows the installed board. The drawing illustrates one possible placement. R1 spans A20 to A25 to clear C5. Jumpers and power rails are omitted.

[Vector placement](assets/placement.svg)

<a name="custom-pcb-build"></a>
## Custom PCB implementation

I drew this version in KiCad, routed it on a 39.5 × 34 mm board and had it fabricated by OSH Park. The schematic and layout below are both plotted from the KiCad source files, so their reference designators match across 14 components and 13 nets.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kicad_schematic_dark.svg">
  <img src="assets/kicad_schematic.svg" width="100%" alt="KiCad schematic of the custom PCB with connectors J1, J2 and J3 and the same reference designators as the layout.">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/layout_dark.svg">
  <img src="assets/layout.svg" width="100%" alt="Custom PCB, 39.5 by 34 mm, with purple solder mask, gold pads and white silkscreen, plotted from the KiCad layout.">
</picture>

The layout drawing shows all 56 front copper segments, the pads and drills of 14 footprints, and the silkscreen.

| Connection | Function |
|:---|:---|
| J1 | Battery |
| J2 | Audio input |
| J3 | Speaker |
| SW1 | Power switch |

[KiCad schematic](hardware/speaker.kicad_sch) &nbsp;·&nbsp; [Vector schematic](assets/kicad_schematic.svg) &nbsp;·&nbsp; [KiCad board](hardware/speaker.kicad_pcb) &nbsp;·&nbsp; [Vector layout](assets/layout.svg)

## Enclosure

<img src="assets/grille.jpg" width="48%" alt="Removable grille above the driver opening"> <img src="assets/rear.jpg" width="48%" alt="Rear controls and audio cable">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/enclosure_dark.svg">
  <img src="assets/enclosure.svg" width="100%" alt="The five printed parts at one scale: base and pillars, front wall, chevron grille, rear wall and top cap.">
</picture>

The base and pillars support the front and rear walls. The grille seats in the front recess. The top cap lifts off so the rear wall can slide upward past the controls.

The viewer uses the five original STL meshes from Onshape. I aligned the lid and grille to their seats and applied the colors of the printed build. The original export positions are preserved in the STL archive.

[Original STL files](cad/assembly.zip) &nbsp;·&nbsp; [Interactive viewer](cad/speaker.stl)

<br>

<sub>**Mahatru Guddamsetty** &nbsp;·&nbsp; University of California, San Diego</sub>
