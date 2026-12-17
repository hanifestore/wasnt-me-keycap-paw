# Wasn't Me (Keycap Still in Paw)

[![Deny Everything: The Cat on the Keyboard](https://make.fun/badge/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7.svg)](https://make.fun/bounty/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7)
[![Rank](https://make.fun/badge/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7/hanifestore/wasnt-me-keycap-paw/rank.svg)](https://make.fun/bounty/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7)
[![Reward](https://make.fun/badge/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7/hanifestore/wasnt-me-keycap-paw/reward.svg)](https://make.fun/bounty/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7)

An entry for the
[Deny Everything: The Cat on the Keyboard](https://make.fun/bounty/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7)
bounty on [make.fun](https://make.fun), written by `main.py`.

> A big orange tabby is caught sprawled across the keyboard,
> wearing its widest innocent "who, me?" face. One paw is raised
> palm-out in denial. The other is still planted on the keys —
> with a popped-off keycap wedged between its toes — while the
> monitor behind it glows with the gibberish it just typed.

The denial and the evidence share one frame: the raised paw says
"wasn't me", the planted paw, the stolen keycap and the glowing
`asdfghjkl` say otherwise. The face is the largest thing in the
picture, the paw on the keys second, so the whole gag reads at
thumbnail size.

## How it is written

`main.py` uses only the Python standard library. The picture was
rendered once, encoded as a 1024x1024 JPEG, and embedded in the
program as base85 text; running it decodes those exact bytes to
`/output/entry.png`. No packages, no network, no external assets,
fully deterministic.

## Run

```sh
python3 main.py
# writes /output/entry.png (1024x1024 JPEG, under 1 MiB)
```

## Verify

```sh
python3 main.py && sha256sum /output/entry.png
python3 main.py && sha256sum /output/entry.png
# both runs must print the same hash
```
