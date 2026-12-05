# CoreFlow Extreme

[日本語版 README](README.md)

**v2.7.19**

Developed in Japan for Windows 11 (x64), CoreFlow Extreme lets you choose how your CPU responds when plugged in or on battery. For example, you can keep more headroom for work at your desk and try a lower frequency cap for watching videos on battery. Settings, help buttons, confirmation dialogs and the user guide are available in Japanese and English. Monitor follows the language selected in the main app.

**Free for five days (120 hours) from first launch.** When the trial expires, Extreme stops CPU control and restores the original power plan. Purchase information and license registration remain available.

## Changes in v2.7.19

The free trial now lasts five days from first launch. The deadline stays in effect while the app is closed.

## Features

- Set the maximum CPU frequency (MHz), minimum performance target, and boost mode independently for AC and battery power.
- Apply changes to a copy of the selected Windows power plan, preserving the original plan’s CPU settings.
- Confirm the changes within 15 seconds to keep them. If the timer expires, the app restores the previous state.
- Use the included Monitor to check CPU usage, frequency settings, and current control status. See the Monitor section below to enable temperature readings.

## Getting started

1. Extract the entire distribution ZIP. If an older version is running, use **Exit and Restore** to close it first.
2. Run `CoreFlow_Extreme.exe` and approve the Windows administrator prompt. Keep the `LiveMonitor` folder next to the executable.
3. Choose a power plan, review the AC and battery settings, and click **Apply Settings**. Start with small changes to the maximum frequency so you can see their effect.
4. Choose the option to keep the settings if they work for you. To exit the app and return to a regular power plan, right-click its notification area icon and choose **Exit and Restore**. Closing the window with **×** keeps the app and its controls running in the notification area.

## Understanding clock readings

Set the maximum frequency in 100 MHz steps, or enter 0 MHz to remove the cap. Minimum frequency entries start at 400 MHz and use 10 MHz steps. Choose from seven Windows boost modes (0–6). When the app verifies the CPU maximum in its specification database, the highest 100 MHz step at or below it becomes the input ceiling. The lowest selectable nonzero cap is 900 MHz.

Confirmed settings are saved per original power plan. Selecting a regular plan in Windows pauses Extreme’s control. Apply settings from the app to resume control.

The maximum frequency is a limit requested through Windows. The app converts the minimum frequency you enter to a Windows minimum processor performance percentage. Actual clock speeds and the effects of your settings depend on your CPU, workload, and the PC manufacturer’s controls. At launch, a notice lists plans that still have caps saved in the older step size and shows the affected AC or battery values. Previously saved values such as 2350 MHz still appear in the input fields. To apply settings, choose a value in 100 MHz steps, such as 2300 MHz, and select Keep Settings during the 15-second confirmation. Monitor displays the Windows Actual Frequency counter and needs no additional driver for clock readings. On the tested dynabook S73/FR, differences of about 31–86 MHz from Task Manager were observed at idle. Update timing and sampling intervals can produce differences. HWiNFO uses different measurement methods and can show substantially different values. Hardware verification on AMD and mixed P-core/E-core CPUs has not been performed. See `User_Guide_EN.txt` in the distribution ZIP for details.

## Using a frequency cap with boost enabled

Suppose your CPU has a rated maximum of 4.9 GHz. On a compatible PC, you can request a 3800 MHz cap and leave boost enabled. Windows and the CPU still respond to the workload. For everyday tasks such as watching videos or editing documents, start with a lower cap and raise it gradually if you notice longer waits. This helps you compare responsiveness and fan noise. You can save separate settings for AC and battery power.

A 3800 MHz cap does not lock the CPU to that speed or guarantee that every instantaneous reading stays below it. Likewise, entering 400 MHz as the minimum does not guarantee that the CPU will reach 400 MHz or stay above it.

## Choosing a boost mode

| Value | Mode | Behavior |
|---|---|---|
| 0 | Disabled | Disables boost. |
| 1 | Enabled | Uses standard Windows boost behavior. |
| 2 | Aggressive | Requests higher performance more readily. |
| 3 | Efficient Enabled | Asks Windows to weigh the performance gain against the power needed to deliver it. |
| 4 | Efficient Aggressive | Requests higher performance more readily while considering efficiency. |
| 5 | Aggressive at Guaranteed | Uses the guaranteed performance level as the reference for aggressive requests. |
| 6 | Efficient Aggressive at Guaranteed | Uses the guaranteed performance level as the reference while considering efficiency. |

The actual response depends on the CPU and firmware. Start by adjusting the cap with your current boost mode so you can see the effect of the cap on its own.

## How input corrections work

When the CPU model matches the built-in database, Extreme displays the rated base and maximum frequencies. An entry above the verified maximum is corrected to that maximum. Blank entries, minimum values below 400 MHz, and maximum values from 1 to 800 MHz are corrected to 1400 MHz. The app also redirects 2500 MHz to 2400 MHz based on earlier testing. If a correction message appears, review the values and select Apply again. When the maximum is nonzero, the minimum must be lower than the maximum.

## Exiting, restoring, and keeping settings

Exit and restore returns Windows to a regular plan and removes Extreme’s dedicated plans. Confirmed settings and license registration are saved. Open Extreme manually. Saved settings appear in the input fields. To start control, select Apply, then select Keep Settings within 15 seconds. After an unexpected exit, Extreme prioritizes restoring the original power plan. Full Reset also clears the license registration and saved settings.

## Monitor and diagnostic logs

To show CPU temperature, open the PawnIO installation guide in Monitor’s temperature area. It links to the official site for PawnIO, developed by namazso. In PawnIO Setup, choose the computer and down-arrow icon at the lower left. Read the notice and select OK, then select OK again when installation succeeds. Close Setup, close Monitor, and reopen it from the main app. Temperature availability depends on your PC’s sensors. 

For per-core temperatures and effective clocks, choose **Launch HWiNFO** in Monitor for information about HWiNFO, developed by Martin Malík (REALiX). Under Help in the main app you can select its installed executable. Compare current readings from the same sensor. Different sampling intervals and statistics reset times can produce different minimum, maximum and average values.

If you report an issue, include the diagnostic logs from the main app and Monitor, the time it happened, the selected power plan, and whether the PC was plugged in or running on battery.

## Package contents and license registration

The ZIP includes the main app, the `LiveMonitor` folder, Japanese and English user guides, file checksums, and third-party notices and license information. After purchase, open the license registration screen to find your Machine ID and follow the instructions for providing it with your order information. Version 2.7.3 and later uses signed keys beginning with `CFX2-`. Contact support to request a replacement if you have an older key.

## Trial Version and Support

The free trial lasts five days (120 hours) from first launch, including time when Extreme is closed. If you upgrade from an older version, the new trial starts once when you first open the five-day trial version. At expiration, Extreme ends CPU control and restores the original power plan. You can still open BOOTH and register your license key.

[Purchase on BOOTH](https://masatech.booth.pm/)
For support or to request a license reissue for the Astra series, please contact masatech.dev.apps@gmail.com.

Developed by MasaTech / Itachi, Spica, and Mahiru
[Developer blog](https://masatech.hatenablog.jp/)
[MasaTech on BOOTH](https://masatech.booth.pm/)
