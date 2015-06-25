**Q: Windows cannot detect the USB COM port of LinkIt ONE**

**A:** Make sure the windows USB COM port driver is installed, and the MS <-> UART switch is in UART mode. Then plug in the LinkIt ONE board.
	If you see an "Alcatel RNDIS" device appears and disappears in the Device Manager when connecting and disconnecting LinkIt ONE, uninstall the COM port driver, launch "device installation settings" in "advanced system window", and choose "Never install driver software from Windows update". Then re-install the COM port drivers and plug in the LinkIt ONE board.

