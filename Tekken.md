## Tekken
- [Separators](#tseparators)
- [Buttons](#tbuttons)
- [Motions](#tmotions)
- [Special Moves](#tspecial-moves)
- [Special States](#tspecial-states)
---
<a name="tseparators"></a>
#### Separators
Use `,` to separate inputs
> `f, 1, 2, b`

<a name="tbuttons"></a>
#### Buttons
Use `1`, `2`, `3`, or `4` for face buttons.  Use `+` to combine inputs.
> `1 2 -> Outputs "1" "2"`
`1+2 -> Outputs "1+2"`

<a name="tmotions"></a>
#### Motions
Directions
Capitalize input to indicate that the button must be held

|&#8598;`ub, u/b`|&#8593;`u`|&#8599;`uf, u/f`|
|---|---|---|
|&#8592;`b`|`N,n`|&#8594;`f`|
|&#8601;`db, d/b`|&#8595;`d`|&#8600;`d, d/f`|
`qcf` and `qcb` (Quarter Circle Forward/Back) are also accepted

<a name="tspecial-moves"></a>
#### Special Moves
Some special moves are accepted (Currently only `ewgf`/`ewhf` and `CDS`)
>`ewgf -> Outputs "f n d/f f 2"`

<a name="tspecial-states"></a>
#### Special States
(instant)While Standing
>`iws, iWS, ws, WS`

(instant)While Running
>`iwr, iWR, wr, WR`

Wall Splat
>`w!, W!`

Wall Break
>`wb!, WB!`

Floor Break
>`f!, F!, fb!, FB!`

Screw
>`s!, S!`

Counter Hit
>`ch, CH`