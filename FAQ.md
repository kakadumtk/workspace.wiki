**Q: Windows cannot detect the USB COM port of LinkIt ONE**

**A:** Make sure the windows USB COM port driver is installed, and the MS <-> UART switch is in UART mode. Then plug in the LinkIt ONE board.
	If you see an "Alcatel RNDIS" device appears and disappears in the Device Manager when connecting and disconnecting LinkIt ONE, uninstall the COM port driver, launch "device installation settings" in "advanced system window", and choose "Never install driver software from Windows update". Then re-install the COM port drivers and plug in the LinkIt ONE board.

**Q: The COM ports appear and disappear when connecting or resetting the board**

**A:** The USB COM ports on LinkIt ONE is emulated by the system-on-chip itself. So when the chip is reset, e.g. after uploading sketches, the COM ports will disappear and reappear.

**Q: Firmware Updater fails to detect the board**

**A:** Make sure you have installed USB COM port driver of LinkIt ONE. Prior the firmware update, make sure the MS <-> UART switch is in MS mode. If the switch is in UART mode, the firmware updater will report a timeout error.

