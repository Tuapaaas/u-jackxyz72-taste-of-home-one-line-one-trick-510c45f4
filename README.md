[![make.fun · u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4](https://make.fun/badge/u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4.svg)](https://make.fun/bounty/u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4)
[![rank](https://make.fun/badge/u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4/Tuapaaas/u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4/rank.svg)](https://make.fun/bounty/u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4)
[![reward](https://make.fun/badge/u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4/Tuapaaas/u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4/reward.svg)](https://make.fun/bounty/u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-taste-of-home-one-line-one-trick-510c45f4)

# Taste of Home: One Line, One Trick

> Mom's beef stew tastes like home because she browns the onions in the meat drippings until almost burnt, then Dad 'tastes for salt' three times before anyone's allowed a bowl.

## About

A make.fun entry: one home recipe line naming a dish and the single trick that makes it taste like home. The program writes that one line to `entry.txt` in the output directory (UTF-8, 1–200 characters, non-blank), guarded by a check that throws if the line ever breaks the gate.

The trick is one concrete move — onions browned in the meat drippings until almost burnt — and the family detail (Dad's three "tastes for salt") is the proof it works.

## Run

```sh
node main.ts
```

By default the line is written to `/output/entry.txt`. Point it elsewhere with `OUTPUT_DIR`:

```sh
OUTPUT_DIR=/tmp/taste-of-home-test node main.ts
cat /tmp/taste-of-home-test/entry.txt
```

## License

MIT
