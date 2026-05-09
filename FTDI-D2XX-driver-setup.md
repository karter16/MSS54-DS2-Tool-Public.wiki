# FTDI D2XX Driver Setup

This guide is for Windows users whose OBD2/K-line cable does not appear in MSS54 DS2 Tool as an **FTDI D2XX** device.

The app can connect in two ways:

- **COM port**: the cable appears as `COM3`, `COM4`, etc.
- **FTDI D2XX**: the app talks directly to an FTDI USB chip through FTDI's D2XX driver.

FTDI's current Windows driver package includes both VCP/COM-port support and D2XX support. You usually do not need two separate drivers. You do need Windows to bind the cable to the FTDI driver.

## Before You Start

Use this guide only for cables that are actually based on FTDI hardware. Many cheap cables are advertised as FTDI but use a different USB chip, or use a clone/custom device ID. In those cases the official FTDI driver may not see the cable.

Do not install random driver packs from forums or download mirrors. Use FTDI's website or the cable vendor's official driver package.

## Download The Official FTDI Driver

1. Open FTDI's driver page:
   <https://ftdichip.com/drivers/>
2. For Windows 10/11, download the Windows driver installer. FTDI describes this as the setup executable containing both VCP and D2XX drivers.
3. If you need the raw driver files for manual Device Manager installation, open:
   <https://ftdichip.com/drivers/d2xx-drivers/>
4. Download the current Windows Desktop driver package for your system:
   - `x86` for 32-bit Windows.
   - `x64` for most normal 64-bit Windows shop laptops/desktops.
   - `ARM64` only for Windows on ARM devices.
5. Extract the ZIP package somewhere easy to find, such as:

```text
C:\Users\<you>\Downloads\FTDI
```

FTDI also publishes a Windows 10/11 installation guide here:
<https://ftdichip.com/document/installation-guides/>

## Try The Easy Installer First

1. Unplug the OBD2 cable.
2. Run the FTDI Windows setup executable.
3. Accept the Windows driver prompts.
4. Plug the OBD2 cable back in.
5. Wait for Windows to finish setting up the device.
6. Open MSS54 DS2 Tool.
7. Go to **Connect**.
8. Click refresh.
9. Check whether the cable appears under **FTDI D2XX**.

If it appears, select it and connect. You are done.

## Manual Device Manager Install

Use this section if the easy installer runs but the cable still does not appear correctly.

1. Plug the OBD2 cable into the computer.
2. Right-click the Windows Start button.
3. Click **Device Manager**.
4. Look for the cable. It may appear under one of these sections:
   - **Ports (COM & LPT)** as **USB Serial Port**.
   - **Universal Serial Bus controllers** as **USB Serial Converter**.
   - **Other devices** as an unknown USB device.
5. Right-click the device.
6. Click **Update driver**.
7. Click **Browse my computer for drivers**.
8. Browse to the folder where you extracted the FTDI driver ZIP.
9. Make sure **Include subfolders** is checked.
10. Click **Next**.
11. Let Windows install the driver.
12. If Device Manager shows both **USB Serial Converter** and **USB Serial Port**, repeat the update process for both entries if either one still shows a warning icon.
13. Unplug the cable, wait a few seconds, then plug it back in.
14. Reopen MSS54 DS2 Tool and refresh the **Connect** page.

## What You Should See

After a successful install, Device Manager will usually show:

- **Universal Serial Bus controllers** -> **USB Serial Converter**
- **Ports (COM & LPT)** -> **USB Serial Port (COMx)**

MSS54 DS2 Tool may show the same cable in both modes:

- **COM port** mode as a COM number.
- **FTDI D2XX** mode as an FTDI serial number.

Use **FTDI D2XX** when available. Use **COM port** if D2XX is not available but the COM port works reliably.

## If Windows Says The Best Driver Is Already Installed

Try this:

1. In Device Manager, right-click the cable.
2. Click **Uninstall device**.
3. If Windows offers **Delete the driver software for this device**, use it only if you are intentionally removing the old/bad driver.
4. Unplug the cable.
5. Reboot Windows.
6. Install the FTDI driver again.
7. Plug the cable back in.

If Windows keeps choosing the wrong driver, use **Update driver** -> **Browse my computer for drivers** and point directly at the extracted FTDI driver folder.

## Non-Genuine Or Clone Cable Notes

Some non-genuine cables use an FTDI-compatible chip or clone. The official FTDI driver may work, but it is not guaranteed.

Common outcomes:

- The cable works as a normal COM port but does not appear in D2XX.
- The cable appears in Device Manager with a warning icon.
- The cable uses a different USB chip, such as CH340 or Prolific, and will never appear as FTDI D2XX.
- The cable has a custom vendor/product ID and needs a driver from the cable seller.

Do not disable Windows driver-signing checks or install modified INF files unless you fully understand the risk. FTDI notes that custom INF changes can affect driver signing/certification, and third-party products may need support from the product vendor.

## Quick Checklist

- Windows 10/11 is installed and up to date.
- The app architecture matches the release ZIP you downloaded: x86, x64, or arm64.
- The cable is plugged directly into the computer, not through a flaky USB hub.
- The official FTDI driver package has been installed.
- Device Manager shows no warning icon for the cable.
- No other tuning/diagnostic program has the cable open.
- MSS54 DS2 Tool has been restarted after driver installation.

If D2XX still does not appear, use **COM port** mode if it is available, or try a known genuine FTDI cable.
