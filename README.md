# HELLO FAMILY THIS IS MOM

[![make.fun](https://make.fun/badge/u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8.svg)](https://make.fun/bounty/u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8)
[![rank](https://make.fun/badge/u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8/achields/mom-learned-to-text-20261220/rank.svg)](https://make.fun/bounty/u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8)
[![reward](https://make.fun/badge/u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8/achields/mom-learned-to-text-20261220/reward.svg)](https://make.fun/bounty/u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8)

Entry for the make.fun competition
[Mom Just Learned to Text: The One-Liner](https://make.fun/bounty/u-namduong-dev1809-mom-just-learned-to-text-the-one-f98f76f8):
one line, at most 120 characters.

## The line (116 characters)

> HELLO FAMILY THIS IS MOM. I MEANT TO TEXT YOUR SISTER. Since you're all here: who took my good Tupperware?? LOVE MOM

The funniest text a mom sends right after learning to text: all caps, meant for one daughter, landed in the family group chat — and instantly pivoted to the real family emergency, the missing good Tupperware.

## Run

```sh
python3 main.py
# or, as the harness does:
MAKEFUN_OUTPUT_DIR=/output python3 main.py
```

`main.py` (Python 3 standard library only) validates the embedded line
before writing it: exactly one line, at most 120 characters, on-subject
details present, and no placeholder text. It writes the line to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (falling back to `./output/entry.txt`),
then reads the file back and verifies it exactly.
