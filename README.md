# t3code-keyboard-pkg

PKGBUILD repository for `t3code-keyboard-bin`: T3 Code with a keyboard shortcuts panel and vim mode,
built from [tomsjansons/t3code](https://github.com/tomsjansons/t3code) (branch `keyboard`). The
fork's release workflow updates `t3code-keyboard-bin/` on every release; don't edit it by hand.

Add to `~/.config/paru/paru.conf`:

```ini
[t3code-keyboard]
Url = https://github.com/tomsjansons/t3code-keyboard-pkg
```

then `paru -Sya && paru -S t3code-keyboard-bin`. Updates come with `paru -Syu`.
