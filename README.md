# Nearness 4U

![Panel](images/panel.png)

A 1-unit Loudest Warning 4U (banana jack) version of Nearness, a minimal panning mixer with seven inputs and two outputs. The closer an input is to an output, the louder it is there.

**Not built or tested yet.** The board passes KiCad's design checks, but nobody has assembled one. The board layout is not included here.

## Interactive bill of materials

Download [`bom/ibom.html`](bom/ibom.html) and open it in a browser. Click a part to see where it goes, and tick parts off as you place them. The "Fitted" column shows which parts are meant for JLCPCB assembly and which are soldered by hand.

The "Mouser" column links to a Mouser search for each part. Where the JLCPCB part is a brand Mouser may not carry, the link is for an equivalent with the same value and package. Check stock and size before you order.

## Files

| What | Where |
|---|---|
| Schematic | [`schematic.pdf`](schematic.pdf), or `nearness_4u.kicad_sch` in KiCad 10 |
| Panel | `Nearness Panel/` |

## Building

- You solder the banana jacks (Cinch 108-0901-001 or 108-0903-001), jumper headers and power header.
- Power is a 4-pin Molex KK header: 1 = +12 V, 2 and 3 = ground, 4 = -12 V. Check your cable, because some 4U systems use the opposite order.

## Credits and license

Based on [Nearness](https://github.com/sarnesjo/nearness) by sarnesjo, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Changes: new board and panel in the 4U format, banana jacks instead of 3.5 mm jacks, a 4-pin Molex power header and different op-amps.

This version is by Metaheuristic Labs, under the same [CC BY-SA 4.0](LICENSE) license.
