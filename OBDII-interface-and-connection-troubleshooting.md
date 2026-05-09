# OBDII interface and connection troubleshooting

Use this page when the Connect screen does not move through the three connection steps: Interface, Ignition, and DS2 Connection.

## Interface not detected

The app can only connect after Windows can see your OBDII interface.

Check these first:

- Plug the USB end into the PC.
- Plug the OBDII end into the car.
- Try a different USB port.
- Click `Check Again` or `Refresh Devices` in the app.
- Unplug the interface, wait a few seconds, then plug it back in.
- Close other diagnostic apps that might already be using the cable.

If the app still does not show an interface, open Windows Device Manager and check whether the cable appears under `Ports (COM & LPT)` or `Universal Serial Bus controllers`.

## Installing FTDI D2XX drivers

Some FTDI-based cables need the FTDI D2XX driver before the app can use them directly.

Recommended path:

1. Download the current FTDI D2XX driver from the FTDI website.
2. Install the driver package.
3. Unplug and reconnect the cable.
4. Reopen the app or click `Refresh Devices`.

If you are using a non-genuine FTDI cable, Windows may not automatically choose the best driver. You may need to update the driver manually in Device Manager.

See also: [FTDI D2XX driver setup](ftdi-d2xx-driver-setup.md)

## Choosing COM port vs FTDI D2XX

If both options are available, the app prefers `FTDI D2XX` because it can read extra cable signals such as KL30 and KL15.

Use `COM port` when:

- Your cable only appears as a COM port.
- The FTDI D2XX driver is not installed.
- The FTDI option does not work with your cable.

If there is more than one device, select the one that matches your cable. Device Manager can help identify which COM port was added when you plugged it in.

## Non-genuine OBDII interfaces

Many low-cost or non-genuine cables work, but they may behave differently from genuine FTDI interfaces.

Possible symptoms:

- The cable only appears as a COM port.
- FTDI D2XX does not detect the cable.
- KL15 does not report correctly.
- The app says ignition is off even when the key is on.

If KL15 is wrong or unknown, you can still try the manual `Connect` button after selecting the device. KL15 is used to help auto-connect; it should not be required for a manual connection attempt.

## Ignition not detected

KL15 means ignition-switched power. The app uses it as a clue that the DME should be awake soon.

Check these first:

- Turn the ignition on.
- Make sure the OBDII connector is fully seated in the car.
- Check that the car battery has enough charge.
- Try unplugging and reconnecting the cable.
- If using a COM port cable, KL15 depends on the cable exposing the DSR modem line correctly.

Some cables do not report KL15 accurately. If you know the ignition is on, select the device and press `Connect` manually.

## DME will not connect

If the interface is selected and ignition is on, the app will try to connect to the DME over DS2.

Check these first:

- Confirm the selected interface is the cable connected to the car.
- Confirm ignition is on.
- Wait a few seconds after turning ignition on, then try again.
- Try manual `Connect`.
- Try unplugging and reconnecting the cable.
- Close any other diagnostic software.
- If the app recently sent a DS2 reboot, wait for the DME to come back online.

If connection keeps failing, save the session log and include it when asking for help.

## Connected but having issues

If the app connects but later loses communication:

- Keep ignition on during reads and writes.
- Avoid bumping the OBDII connector or USB cable.
- Do not let the laptop sleep.
- Do not run other diagnostic software at the same time.
- If KL15 turns off, the app may close the DS2 session because the DME is likely shutting down.

For write operations, make sure the car battery and laptop battery are in good condition before continuing.

## What logs to send when asking for help

Useful information:

- App version.
- Windows version.
- Cable type, if known.
- Whether the app used `FTDI D2XX` or `COM port`.
- What step failed: Interface, Ignition, or DS2 Connection.
- The session log from the failed attempt.

Logs are usually the fastest way to see whether Windows did not detect the cable, the ignition signal was missing, or the DME rejected/timed out during DS2 communication.