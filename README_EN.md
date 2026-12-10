# CoreFlow Extreme

[日本語版 README](README.md)

CoreFlow Extreme is a CPU tuning application for Windows 11 (x64), developed in Japan.

You can save separate maximum CPU frequency limits, reference values for minimum CPU frequency, and boost modes for different situations, such as working with your laptop plugged in or watching videos on battery power.

Setting names, descriptions accessible through the adjacent [?] buttons, confirmation screens, and the user guide are available in Japanese. Switching the main application to English also switches Monitor to English.

**Free 5-day (120-hour) trial from the first launch.** When the trial expires, CPU control ends, and the original power plan is restored. Purchase information and license registration remain accessible after the trial expires.

**CoreFlow Extreme is designed to bridge the gap between the advertised specifications and real-world performance of thin laptops through CPU frequency control.**

- For example, many thin laptops can briefly boost to 3.6 GHz but are subsequently throttled by thermal and power limits, resulting in effective performance closer to 2.5 GHz.
- The idea behind CoreFlow Extreme is to make CPU frequency and turbo boost behavior readily adjustable through a GUI, allowing users to aim for stable processing performance at a frequency such as 3.2 GHz.
- Even the developer's own dynabook laptop, equipped with an Intel Core i7-10510U and originally priced in the ¥200,000 range, was found to reach 100°C while delivering only around half of its potential performance.

## Key Features

- Independently configure the maximum frequency (MHz), reference minimum frequency, and boost mode for AC power and battery operation.
- Apply settings to a duplicate of the selected Windows power plan. This allows you to experiment without modifying the CPU settings of the original power plan.
- After applying settings, click [Keep These Settings] within 15 seconds to confirm them. If the confirmation period expires, the previous state is restored.
- The included Monitor displays observed CPU clock speeds, CPU usage, configured upper and lower limits, and the current control status. If you would like to monitor CPU temperatures, please refer to the "Monitor and Diagnostic Logs" section below.

## Getting Started

1. Extract the entire contents of the distributed ZIP archive, preserving its folder structure. If an older version is running, close it first using [Exit and Restore].
2. Launch CoreFlow_Extreme.exe and approve the Windows administrator permission prompt. Keep the LiveMonitor folder in the same directory as the main application.
3. Select the power plan you want to configure, review the AC and battery settings, and click [Apply Settings]. When getting started, adjusting only the maximum frequency in small increments makes it easier to observe the changes.
4. If everything works as expected, click [Keep These Settings]. To completely exit the application and return to your normal power plan, right-click the notification area icon and select [Exit and Restore]. Closing the window using the [X] button in the upper-right corner minimizes the application to the notification area, where CPU control continues.

## Understanding Frequency Settings

The maximum frequency limit can be set from 900 MHz in 100 MHz increments. Setting it to 0 MHz removes the configured upper limit.

The minimum frequency can be entered from 400 MHz in 10 MHz increments.

You can select from seven Windows boost modes (0–6).

If the CPU specification database provides a verified maximum frequency, the highest selectable value is the largest 100 MHz increment that does not exceed the CPU's specified maximum frequency.

Confirmed settings are saved separately for each original power plan. Selecting a normal power plan in Windows stops Extreme's CPU control. Control can be resumed by applying the settings again from the main application.

The maximum frequency is an upper limit requested through Windows. The minimum frequency input is used to calculate the Windows minimum processor performance setting (%).

Actual clock speeds and the effects of these settings vary depending on the CPU, workload, PC manufacturer's control mechanisms, and other factors.

If a maximum frequency value saved using an older version's frequency increments is detected at startup, the application displays the affected power plan name and its AC and DC values.

Previously saved values, such as 2350 MHz, remain visible in the input fields. To apply the settings, select a valid value in 100 MHz increments, such as 2300 MHz, and confirm it through the 15-second safety confirmation screen.

Monitor obtains its clock speed readings from Windows Actual Frequency. No additional driver is required for clock speed monitoring.

During testing on a dynabook S73/FR, visual comparisons at idle showed differences of approximately 31–86 MHz between Monitor and Windows Task Manager. Differences may occur due to update timing, sampling intervals, and other factors.

HWiNFO uses a different measurement method, so its readings may differ considerably.

Testing on physical hardware with AMD processors or hybrid CPUs featuring both P-cores and E-cores has not been conducted.

For more information, please refer to "使い方_JP.txt" in the distributed ZIP archive.

## Using Maximum Frequency and Boost Together

For example, if a CPU has an advertised maximum frequency of 4.9 GHz, setting the maximum frequency limit to 3800 MHz while keeping boost enabled allows Windows and the CPU to respond to workloads based on those settings in supported environments.

For video playback or document editing, try starting with a lower maximum frequency limit. If processing delays become noticeable, gradually increase the limit. This makes it easier to compare changes in performance and fan noise.

Separate values can be saved for AC power and battery operation.

The maximum frequency limit does not lock the CPU at 3800 MHz. There is no guarantee that all observed clock speeds, including momentary readings, will always remain within the specified limit.

Similarly, setting the minimum frequency to 400 MHz does not guarantee that the actual CPU frequency will drop to 400 MHz or remain at or above 400 MHz.

## Choosing a Boost Mode

| Value | Mode | Behavior |
|---|---|---|
| 0 | Disabled | Disables CPU boost. |
| 1 | Enabled (Standard) | Uses standard Windows boost behavior. |
| 2 | Aggressive | Requests higher performance more aggressively. |
| 3 | Efficient Enabled | Uses boost while considering the balance between the performance required for a task and the power consumed to achieve it. |
| 4 | Efficient Aggressive | Requests higher performance aggressively while also considering power efficiency. |
| 5 | Aggressive at Guaranteed | Aggressively requests performance based on the guaranteed performance level. |
| 6 | Efficient Aggressive at Guaranteed | Requests performance based on the guaranteed performance level while also considering power efficiency. |

Actual behavior varies depending on the CPU and firmware.

When getting started, it is recommended to leave the current boost mode unchanged and adjust only the maximum frequency limit. This makes it easier to evaluate the effects of each setting separately.

## Input Validation and Automatic Corrections

If the CPU model matches an entry in the built-in database, its advertised base and maximum frequencies are displayed.

If an entered value exceeds the verified upper limit, the input field is automatically corrected to that limit.

Blank fields, minimum frequency values below 400 MHz, and maximum frequency values between 1 and 800 MHz are corrected to 1400 MHz.

As a workaround based on testing on physical hardware, 2500 MHz is corrected to 2400 MHz.

If a correction notification appears, review the values and click [Apply Settings] again.

When the maximum frequency is set to a value other than 0, the minimum frequency must be lower than the maximum frequency.

## Exiting, Restoring, and Saving Settings

Selecting [Exit and Restore] returns Windows to its normal power plan and removes the dedicated power plan created by Extreme.

Confirmed settings and license registration information are retained.

Extreme is launched manually. Previously saved settings are displayed in the input fields.

To begin CPU control, click [Apply Settings] and select [Keep These Settings] within 15 seconds.

Following an unexpected termination, restoring the original power plan takes priority.

Selecting [Full Reset] also removes the registered license and saved settings.

## Monitor and Diagnostic Logs

### Displaying CPU Temperatures

To display CPU temperatures, click [View PawnIO Installation Instructions] in Monitor's temperature section and obtain PawnIO, developed by namazso, from its official website.

1. In the PawnIO setup window, click the computer icon with a downward arrow in the lower-left corner.
2. Read the instructions and click [OK].
3. When the installation success message appears, click [OK] again.
4. Close the setup window and then close Monitor.
5. Reopen Monitor by clicking [Show Monitor] in the main application.

Temperature monitoring availability depends on the sensors installed in your PC.

### Using HWiNFO

If you would like to examine individual core temperatures and effective clock speeds in greater detail, click [Launch HWiNFO] in the upper-right corner of Monitor to access information about HWiNFO, developed by Martin Malík (REALiX).

You can specify the installed HWiNFO executable through [Help] in the main application.

When comparing temperatures, compare the current readings from the same sensor.

Differences in sampling intervals or the times at which statistics were reset may result in different maximum, minimum, and average readings.

### Reporting Issues

When reporting an issue, please provide the diagnostic log saved through [Save Diagnostic Log...] in the main application, along with Monitor's diagnostic log.

Please also include the following information:

- The date and time the issue occurred
- The active power plan
- Whether the PC was running on AC power or battery power

## ZIP Archive Contents and License Registration

The distributed ZIP archive includes:

- The main application
- LiveMonitor
- Japanese and English user guides
- A list of file hashes
- Third-party software notices and license documentation

After purchasing the application, check the Machine ID displayed on the license registration screen and follow the provided instructions using your order information.

Starting with v2.7.3, CoreFlow Extreme uses digitally signed license keys beginning with CFX2-.

If you have an older license key, please contact support to request a replacement.

## Free Trial and Support

The free trial lasts for 5 days (120 hours) from the first launch.

The trial period continues to elapse even while the application is closed.

If you are upgrading from an older version, you can use this new 5-day trial once, starting from the first launch of the version that includes the new trial system.

When the trial expires, Extreme stops CPU control and restores the original power plan.

Access to the BOOTH purchase page and license key registration remains available after the trial expires.

**Purchase on BOOTH**

For technical support or license reissues for the CoreFlow series, please contact:

masatech.dev.apps@gmail.com

**Development**

MasaTech / Itachi, Spica, Mahiru

Development Blog https://masatech.hatenablog.jp/

BOOTH – MasaTech https://masatech.booth.pm/items/8795968
