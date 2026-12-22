# Phone Dash firmware

Update files for the ESP32 Phone Dash. The ESP32 reads `version.txt` (number, size, MD5)
and downloads `PhoneDash-<number>.bin` when the number is higher than its own.

This branch is separate from the bike dashboard on `main`. Don't merge it.
