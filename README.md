# Sony ZV-E1 English Menu / Language Unlock Guide

Guide for unlocking the English menu and all languages on a Japanese or Korean Sony ZV-E1 using PMCA and Zadig on Windows.

This is a beginner-friendly rewrite of the working method shared by [mwstandsfor](https://github.com/mwstandsfor) in the Sony-PMCA-RE issue tracker, with extra context for the most common failure point: the camera becomes a second USB device after switching into service mode, so the driver must be installed twice.

## What This Does

This method uses PMCA service mode to enable the hidden language menu on region-locked Sony ZV-E1 bodies. It does not flash camera firmware. It changes internal camera settings so the camera can show `English` and other languages in the menu.

Tested personally on:

- Sony ZV-E1
- Firmware version 2.10
- Windows 10/11 workflow

Other firmware versions may work, but they are not guaranteed.

## Important Warning

This is not an official Sony procedure. You are using reverse-engineered tools and replacing USB drivers temporarily.

- Do not disconnect the camera until the language unlock is complete.
- Do not let the computer sleep during the process.
- Use a charged camera battery. At least 50% is recommended.
- Close Sony Imaging Edge, photo import tools, cloud sync tools, or anything else that may access the camera over USB.
- You may affect warranty, camera behavior, or Windows USB driver state.
- Continue only if you accept the risk.

The most important point:

> After PMCA first switches the camera into service mode, the camera may look disconnected. Do not unplug it. Open Zadig again and install `libusb-win32` for the new `Sony USB Device`.

## Included Tools

The Windows tools used by this guide are included in this repository under [`tools/`](./tools/):

| File | Size | SHA-256 |
| --- | ---: | --- |
| [`zadig-2.8.exe`](./tools/zadig-2.8.exe) | 5.0 MB | `20e4cd7b6768718848f603fe928f36e207dc5ca96fc9db7085d841410d0abae4` |
| [`pmca-gui-v0.18-22-ga82f5ba-win.exe`](./tools/pmca-gui-v0.18-22-ga82f5ba-win.exe) | 9.8 MB | `736aed35a3e88ed3feb87b132ef056bb274c91b52e18b1bcee6ad287652a2afc` |

You can also get Zadig 2.8 from its original release page:

- <https://github.com/pbatard/libwdi/releases/tag/v1.5.0>

PMCA v0.18-22 was discussed in Sony-PMCA-RE issue #489. It is not the official stable v0.18 release, but multiple users reported that this build works better for service-mode language unlock:

- <https://github.com/ma1co/Sony-PMCA-RE/issues/489>

Scan downloaded executables before running them.

## Requirements

- A Japanese or Korean Sony ZV-E1.
- A Windows 10 or Windows 11 PC.
- A USB-C cable that supports data transfer.
- A charged camera battery.
- `zadig-2.8.exe`.
- `pmca-gui-v0.18-22-ga82f5ba-win.exe`.

## Before You Start

1. Charge the camera battery above 50%.
2. Plug the computer into power.
3. Close Sony Imaging Edge and any photo-import software.
4. Put both tools somewhere easy to find, such as your Downloads folder.
5. Set the camera USB connection mode to Mass Storage.

On a Japanese ZV-E1, Mass Storage is usually shown as `マスストレージ`. If you cannot find it, look for a USB connection mode setting such as `USB接続モード`.

## Main Method: PMCA GUI

### 1. Connect the Camera in Mass Storage Mode

1. Turn on the camera.
2. Open the camera menu.
3. Find the USB connection mode.
4. Select `マスストレージ` / Mass Storage.
5. Connect the camera to the Windows PC with a data-capable USB-C cable.

Windows may open a storage/import window. That is normal.

### 2. Install the First Driver with Zadig

1. Right-click `zadig-2.8.exe`.
2. Choose `Run as administrator`.
3. In Zadig, open `Options`.
4. Enable `List All Devices`.
5. In the device dropdown, select the camera. It may appear as `ZV-E1`, `Sony Camera`, `Sony Digital Still Camera`, or a similar name.
6. In the driver target field, choose `libusb-win32 (v1.2.7.3)`.
7. Click `Install Driver` or `Replace Driver`.
8. Leave Zadig open.

If the camera does not appear:

- Check that the USB cable supports data.
- Make sure the camera is on.
- Make sure the camera is in Mass Storage mode.
- Make sure `Options > List All Devices` is enabled in Zadig.

### 3. Start PMCA Service Mode Once

1. Run `pmca-gui-v0.18-22-ga82f5ba-win.exe`.
2. Open the `Tweaks` tab.
3. Click `Start tweaking (service mode)`.

This first attempt may fail. The camera may appear to disconnect from Windows.

Do not unplug the camera. Do not turn it off.

This step switches the camera from its normal USB mode into service mode. Windows now sees it as a different USB device, so it needs a second driver installation.

### 4. Install the Second Driver for `Sony USB Device`

Keep the camera connected.

1. Go back to Zadig 2.8.
2. Open the device dropdown again.
3. Look for a device named `Sony USB Device` or something very similar.
4. Select `libusb-win32 (v1.2.7.3)`.
5. Click `Install Driver` or `Replace Driver`.

This is the step most people miss. You are not selecting the original `ZV-E1` entry anymore. You are selecting the service-mode `Sony USB Device`.

### 5. Run PMCA Tweak Again

1. Go back to PMCA GUI.
2. Open the `Tweaks` tab again.
3. Click `Start tweaking (service mode)` again.
4. A tweak window should appear.
5. Select the option named something like:
   - `Unlock all languages`
   - `Unlock languages`
   - `Enable all languages`
6. For beginners, change only the language option.
7. Apply the change and wait until PMCA finishes.

Do not unplug the camera before PMCA is done.

### 6. Reboot the Camera and Select English

1. Turn off the camera.
2. Disconnect the USB cable.
3. Turn the camera on again.
4. Open the camera menu.
5. Go to the toolbox / suitcase settings area.
6. Look for `言語`, `Language`, `エリア`, `エリア/日時設定`, or the item with a book and `A` icon.
7. Select `English`.

If you do not see English immediately, fully power-cycle the camera and check again.

## Restore the Windows Driver to WinUSB

After unlocking, if Windows no longer recognizes the camera normally, switch the regular camera device back to `WinUSB`.

1. Connect the camera to the PC and turn it on.
2. Open Zadig 2.8 as administrator.
3. Enable `Options > List All Devices`.
4. Select the normal camera device, such as `ZV-E1`. Do not select `Sony USB Device`.
5. Choose `WinUSB`.
6. Click `Replace Driver`.
7. Disconnect and restart the camera.

If the camera already works normally for photo transfer, you may not need to do this.

## Troubleshooting

### PMCA says `Only libusb drivers are supported for service mode`

This usually means the first driver was installed, but the service-mode driver was not.

Do not unplug the camera. Open Zadig, find `Sony USB Device`, and install `libusb-win32` for that device.

### Zadig does not show `Sony USB Device`

Make sure you already clicked `Start tweaking (service mode)` in PMCA. The `Sony USB Device` entry appears only after the camera switches into service mode.

If it still does not appear:

- Try another USB-C data cable.
- Try another USB port.
- Avoid hubs or docks.
- Close camera/import software.
- Re-enable `Options > List All Devices` in Zadig.
- Try switching the camera from Mass Storage to MTP, then back to Mass Storage, and repeat the process.

### The tweak checkbox unchecks itself

The PMCA version may be wrong. Use `pmca-gui-v0.18-22-ga82f5ba-win.exe`.

### English still does not appear

Turn the camera off completely, wait a few seconds, turn it on again, then look in the toolbox / suitcase settings area for `言語` or `Language`.

### The language list behaves strangely

Some users reported that scrolling through the language list caused the camera to return to the original language. Select only the language you need and avoid repeatedly testing every language.

### Does this work on the Korean ZV-E1?

At least one user reported success with a Korean ZV-E1 in the original GitHub issue. It is not guaranteed for every body or firmware version.

### Does this work on the Japanese ZV-E1?

The original issue was about the Japanese ZV-E1 lacking an English menu. The mwstandsfor method was reported to work, and other users later confirmed success.

## Success Checklist

You are done when:

- PMCA successfully applies `Unlock all languages`.
- The camera shows `言語` / `Language` after reboot.
- `English` appears in the language list.
- The Sony ZV-E1 menu is now in English.

## Sources and Credits

- Main Sony ZV-E1 language unlock discussion: <https://github.com/ma1co/Sony-PMCA-RE/issues/403>
- mwstandsfor ZV-E1 instructions: <https://github.com/ma1co/Sony-PMCA-RE/issues/403#issuecomment-2322745564>
- mwstandsfor 2026 follow-up: <https://github.com/ma1co/Sony-PMCA-RE/issues/403#issuecomment-4278606500>
- Korean ZV-E1 success report: <https://github.com/ma1co/Sony-PMCA-RE/issues/403#issuecomment-4364451668>
- Service-mode second-driver explanation: <https://github.com/ma1co/Sony-PMCA-RE/issues/513>
- PMCA v0.18-22 discussion: <https://github.com/ma1co/Sony-PMCA-RE/issues/489>
- Zadig 2.8 release: <https://github.com/pbatard/libwdi/releases/tag/v1.5.0>
- Sony-PMCA-RE official v0.18 release: <https://github.com/ma1co/Sony-PMCA-RE/releases/tag/v0.18>
