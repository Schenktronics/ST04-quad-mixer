<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-light.png">
  <img src="docs/images/logo-dark.png" alt="Schenktronics" width="320">
</picture>

# ST-04 Quad Mixer

A 6HP Eurorack four-channel active mixer from **Schenktronics**. Each channel has an input jack and a level knob that takes it from silent up to full level. The four channels are summed into two outputs: a non-inverting mix (+) and an inverted one (-). Unplugged inputs are silent, so only the channels you patch affect the mix.

<img src="docs/images/outline-front.svg" alt="Quad Mixer front panel" width="120">

## Features

- 6HP (30 mm wide), 20 mm deep, powered from ±12 V
- Four channels, each with a level knob from silent to x1
- Two outputs: + (the mix) and - (the mix, inverted)
- Empty inputs are silent, so unused channels add nothing
- A resettable fuse on each power rail
- Kits come with the surface-mount parts already soldered and tested: 48 through-hole joints to build

## Documentation

| Document | For | PDF |
|----------|-----|-----|
| [User Manual](docs/manual.md) | Using the module | [PDF](docs/pdf/ST-04_Quad_Mixer_User_Manual.pdf) |
| [Assembly Guide](docs/assembly-guide.md) | Building the kit | [PDF](docs/pdf/ST-04_Quad_Mixer_Assembly_Guide.pdf) |
| [Bill of Materials](docs/BOM.md) ([CSV](docs/BOM.csv)) | Parts and sourcing | |

To match the pre-fitted parts to the BOM, open the [main PCB layout](https://ecadforge.app/?url=https%3A%2F%2Fgithub.com%2FSchenktronics%2FST04-quad-mixer%2Fblob%2Fmain%2Fhardware%2Fmixer%2F4ch%20Mixer.kicad_pcb&view=pcb) in your browser and switch to the back of the board. The [schematic](https://ecadforge.app/?url=https%3A%2F%2Fgithub.com%2FSchenktronics%2FST04-quad-mixer%2Fblob%2Fmain%2Fhardware%2Fmixer%2F4ch%20Mixer.kicad_sch&view=schematic) shows how the parts connect.

## Repository layout

```
hardware/
  ST-04_Quad Mixer.step           3D model of the assembled module
  mixer/                          Main PCB (KiCad 10)
    4ch Mixer.kicad_sch             Schematic
    4ch Mixer.kicad_pcb             PCB layout
    4ch Mixer.step                  3D model
    lib/                            Custom symbols and footprints
  panel/                          Faceplate (KiCad 10, made as an aluminum PCB)
    4ch Mixer Faceplate.kicad_pcb   Faceplate layout
    4ch Mixer Faceplate.step        3D model
  jig/                            3D-printable solder jig (see below)
    ST-04_Solder_Jig.stl            Holds the pots and jacks while you solder
docs/                             Manual, assembly guide, BOM, images
  pdf/                              PDF versions of the manual and assembly guide
```

The `.github/` folder holds the automation that builds the PDFs. You can ignore it.

## Fabrication

| Board | Size | Layers | Thickness | Notes |
|-------|------|--------|-----------|-------|
| Main PCB | 30 x 100 mm | 2 | 1.6 mm | Standard green is fine. Surface-mount parts on the back. |
| Faceplate | 30 x 128.5 mm | 1 | 1.6 mm | Aluminum PCB, white solder mask, black silkscreen. Only the front copper layer is used, so FR4 works too. |

## Sourcing your own parts

The [BOM](docs/BOM.md) lists every part, including the surface-mount ones the kits ship with already soldered. The jack pads are oval so the board can also take panel-mount style jacks, which may be easier to source. The CUI MJ-3507 is one example: its sleeve is a solder lug rather than a pin, so each one needs a short wire from that lug to the jack's square pad.

## Solder jig (optional)

[`hardware/jig/ST-04_Solder_Jig.stl`](hardware/jig/ST-04_Solder_Jig.stl) is a 3D-printable jig (42 x 115 x 17.5 mm) that holds the four pots and six jacks square and centered while you solder them. It replaces the faceplate as the alignment guide, so you fit the faceplate after soldering.

1. Print it in PLA, pockets facing up. It needs no supports.
2. Fit the power header and check for shorts first, as in Steps 1 and 2 of the [Assembly Guide](docs/assembly-guide.md).
3. Take the nuts off the jacks.
4. Fit the pots and jacks into the front of the PCB, the side with the part outlines. Don't solder them yet.
5. Lower the jig over the parts, pockets down, with the end engraved "RV1" over RV1. Wiggle it until every pot and jack seats in its pocket, with the pot shafts in the round holes. The pocket mouths are chamfered to guide the parts in.
6. Turn the whole stack over so the jig sits on the bench and the back of the PCB (printed "ST-04 v1.0") faces up. Solder all the joints. The board sits 4 mm above the jig, so the plastic stays well clear of the iron.
7. Lift the board out of the jig and continue from the faceplate step of the Assembly Guide.

The pockets are a close fit (0.1 mm per side). If your printer makes holes small and the jack threads or pot shafts won't drop in, try a slightly larger horizontal-expansion or hole-compensation setting in your slicer.

## License

This hardware design and its documentation are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). See [LICENSE](LICENSE).

The Schenktronics name and logo are trademarks of Schenktronics LLC and are not covered by the CC BY-NC-SA 4.0 license.

## Links

- Shop: <https://schenktronics.com/product/st-04/>
- Docs page: <https://schenktronics.com/docs/st-04/>
- Website: <https://schenktronics.com>
