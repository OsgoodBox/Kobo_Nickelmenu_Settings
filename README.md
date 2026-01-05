# Kobo Libra Colour – NickelMenu config (my personal setup)

This repo contains **my personal NickelMenu configuration** for the Kobo Libra Colour.

It’s not meant to be perfect, minimal, or “best practice”.  
It’s just where I landed after a lot of trial, error, and yelling at an e-reader.

If it helps you, great. If not, feel free to cherry-pick or ignore it.

---

## What this is

- A NickelMenu config that:
  - Adds quick access to things I actually use
  - Exposes games and the browser
  - Keeps power actions explicit
  - Separates Main / Reader / Browser menus
- Tested on **Libra Colour**, current firmware (at time of writing)
- Uses fake separators (`dbg_toast`) because real separators are fragile

This is **not** an endorsement of NickelMenu stability, Kobo firmware quality, or anything else.

---

## Installation

Put the `nickelmenu.cfg`config file here (you may need to rename it `config`):

```
KOBOeReader/.adds/nm/config

```

Reboot the device after editing.


## Notes / gotchas

- Spacing matters. NickelMenu is extremely literal.
- nickel_extras :word_scramble is correct. nickel_extras: word_scramble will cause weird behavior
- :main is not global. If you want something in the reader, you must add it to :reader.
- Games are individual extras, not a single “Games” entry. They assume you enabled `devmodeon`
- Browser is opened via nickel_browser :modal, not nickel_extras.
- Settings does not have a stable NickelMenu target; I use Home and then Kobo’s own UI.
- Sleep / wake on Kobo firmware can be flaky. If this config causes issues for you, remove power actions first.


### Why the separators look weird

They’re fake.

```
menu_item :main :---------------- :dbg_toast :
```

This is intentional. Real separators have broken parsing for me before.
The toast ones are ugly but reliable.

## Final disclaimer

This is not:

- “the right way”
- “the safest way”
- “a recommendation from Kobo”

It’s just my setup, frozen at a point where I stopped touching it.

Use at your own risk. If it helps you, great — that’s why it’s here.

