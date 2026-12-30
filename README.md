# BIQU × FOXLT Infinity Bed

OTA firmware for the [Infinity Bed P1 and P2](https://biqu.equipment/products/foxlt-infinity-bed) controller, compatible with Bambu Lab P1P, P1S and P2S printers.

## Firmware downloads

| Version | Description | Download |
| --- | --- | --- |
| V1.0.0 | Original factory firmware | [infinity_bed_v1.0.0.bin](https://raw.githubusercontent.com/bigtreetech/Infinity_Bed/master/Firmware/v1.0.0/infinity_bed_v1.0.0.bin) |
| V1.1.0 | Improved bed cleaning and print queue handling | [infinity_bed_v1.1.0.bin](https://raw.githubusercontent.com/bigtreetech/Infinity_Bed/master/Firmware/v1.1.0/infinity_bed_v1.1.0.bin) |

## How to update

1. Download the `.bin` file for the version you want to install. Both files are OTA images for the Infinity Bed controller.
2. When the printer and the bed are idle, open **Infinity Bed Hub** in your browser and go to **System Settings → OTA → Firmware Update**.
3. Choose **Select .bin file** and select the downloaded file. The upload starts automatically. Keep the controller powered on until it restarts.
4. Reload the page and check the firmware version.

**Upgrading from V1.0.0 to V1.1.0?** Before the first cleaning cycle, clear the bed, the printer chamber and the space below the bed. Check the printer binding, then run **System Settings → Command → Module Z-Axis Calibration**. Stay with the printer until calibration finishes.

## V1.0.0 — Factory firmware

Initial release with printer pairing, file management, print queues and automatic bed cleaning.

## Update content for V1.1.0

1. **Print queue.** With the queue enabled and jobs waiting, Infinity Bed can clean the bed after a print started on the printer finishes normally, then start the first queued job.
2. **Bed positioning.** The controller checks the Z-axis homing status when cleaning starts. If Z is homed, it moves to the cleaning position for the printer model. Otherwise, it uses the optical calibration curve to plan the descent.
3. **AMS mapping.** The print dialog shows slot colors and materials and lets you change the mapping before submitting a job.
4. **Troubleshooting.** The web interface explains why a queue cannot start and gives more specific messages for calibration and cleaning failures.
5. **Serial output.** Routine application and diagnostic logs are disabled.
