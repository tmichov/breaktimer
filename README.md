# breaktimer

Break reminder for i3 on X11, for when you lock in and forget to move or blink.

- Every 20 min of active use: a small eye-break card for 20 s.
- Every 50 min of active use: a fullscreen 5-minute break screen.
- 5+ min without keyboard/mouse input (away, locked, suspended) counts as a break and resets both timers.

## Usage

```
breaktimer                        run the timer
breaktimer --demo                 preview: eye card 5 s, then break screen 10 s
breaktimer --show eye|break [s]   show one screen now, optionally for s seconds
breaktimer --pause MIN            no reminders for MIN minutes (timers freeze); --pause 0 resumes
breaktimer --test                 run self-checks
```

Timings, colors and break tips are constants at the top of the script.

## Requirements

Python 3, GTK 4 with PyGObject, libXss, i3 (`i3-msg`), `notify-send`. A compositor (e.g. picom) for the fades.

## Install

```sh
ln -s "$PWD/breaktimer" ~/.local/bin/breaktimer
```

In `~/.config/i3/config`:

```
exec_always --no-startup-id "pkill -f '^python3 .*/breaktimer'; ~/.local/bin/breaktimer"
bindsym $mod+Escape exec --no-startup-id pkill -f '^python3 .*/breaktimer --show'
```

`$mod+Escape` dismisses the eye card or break screen immediately.
