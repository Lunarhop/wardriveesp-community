# WardriveESP for the M5Stack Cardputer ADV and LilyGO T-Embed CC1101

RocketGod's WardriveESP 1.7.12, with support for both boards' own screens. It links to Wardrive Go
and scans like any WardriveESP board. The firmware detects which board it is on at boot, so one
image covers both.

- **Cardputer ADV:** the 1.14" 240x135 ST7789V2 screen, landscape, shows a dashboard: the
  WARDRIVE title, a state pill (USB / Bluetooth / in range), the big network count, mode and
  channel, captures, and the activity bars spread across the screen. The keyboard isn't wired
  up, so it stays on the dashboard page.
- **T-Embed CC1101:** the 1.9" 170x320 ST7789 screen, portrait, shows the same dashboard in the
  slim layout. The encoder's push-button pages the dashboard; hold it for dark. The CC1101 radio
  and the microSD slot aren't used by WardriveESP, so no runs are saved to the card.

Both boards are detected by their own hardware: the Cardputer ADV by its TCA8418 keyboard
controller on I2C 8/9, the T-Embed by its BQ25896 charger on I2C 8/18. If detection ever fails,
pick the board by hand over USB serial (115200 baud) with `board cardputer_adv` or
`board tembed_cc1101`, then reboot. The pick is stored, so it only needs doing once.

No GPS on either board: the phone stamps locations. The version is still 1.7.12, so the app
won't offer an update to stock WardriveESP — but a future update to a newer stock version
would remove both screens' support.

Tested on hardware: both boards flashed, screens working with correct orientation, paired to
Wardrive Go and submitting scans.

Source, pins and build steps:
https://github.com/Lunarhop/wardriveesp-cardputer-tembed-s3
