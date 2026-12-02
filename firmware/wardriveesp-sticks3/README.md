# WardriveESP for the M5Stack StickS3

RocketGod's WardriveESP 1.7.12, with support for the StickS3's own screen. It links to Wardrive Go
and scans like any WardriveESP board.

- **Display:** the 1.14" 135x240 ST7789P3 screen, driven landscape 240x135, shows the same
  dashboard as the Cardputer ADV: the WARDRIVE title, a state pill (USB / Bluetooth / in range),
  the big network count, mode and channel, captures, and the activity bars.
- **Pages:** three pages, like the bigger screens — dashboard, channels (a 2.4 GHz bar chart with
  the current channel highlighted), and board info (board, firmware, link, uptime, captures).
  The mini panels were the only ones in the firmware that didn't render pages 1 and 2; this
  port adds them at the mini size, using the same data the other screens already show. The
  page dots at the bottom right show which page you're on.
- **Buttons:** KEY1 (the large front button, GPIO 11) pages forward, KEY2 (the side button,
  GPIO 12) pages back. Hold KEY1 about 1.2 s to go dark / come back (stealth). Hold KEY2 2 s
  to power off (deep sleep; press KEY2 again to wake). The power button is the PMIC's
  PWR_BTN (single-click on/reset, double-click off) — not a GPIO.
- **Power:** the LCD has no power until the M5PM1 PMIC's GPIO2 is driven high (the 3V3_L3B
  rail). The probe does the five I2C writes (0x6E @ 100 kHz), verifies the rail, waits 100 ms,
  then drives the panel — the same lesson as the T-Watch Ultra's ALDO2.
- **Detection:** the board is fingerprinted by the M5PM1 device ID 0x2050 **and** the BMI270
  chip ID 0x24 on I2C SDA G47 / SCL G48 @ 100 kHz. The M5PM1 alone also matches the
  M5StampS3Bat, so the BMI270 is what makes it a StickS3. If detection ever fails, pick the
  board by hand over USB serial (115200 baud) with `board sticks3`, then reboot. The pick is
  stored, so it only needs doing once.

No microSD slot on the StickS3, so no runs are saved to the card. No GPS on this board: the
phone stamps locations. The version is still 1.7.12, so the app won't offer an update to stock
WardriveESP — but a future update to a newer stock version would remove the screen support.

Tested on hardware: flashed, screen working with correct orientation, buttons paging through
all three pages, paired to Wardrive Go and submitting scans.

Source, pins and build steps:
https://github.com/Lunarhop/wardriveesp-sticks3
