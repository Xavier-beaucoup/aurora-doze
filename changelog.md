## v1.5.0
- Fixed: the profile moving to the next one by itself. The Action button used to cycle the profile on every tap; it now only shows the status
- Profile changes are now logged with their source (ui, cli or automation)
- New Live card: GMS CPU, accurate RAM (PSS), processes, battery with temperature, battery draw in mA and Doze state, with smooth numbers and mini graphs
- Live refreshes every 3 seconds while Home is open, using a light command that reads /proc and /sys only
- Standby bucket and held wakelocks shown under Live
