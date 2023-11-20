This is a temporary fix to the red flashing light after a reboot of the iHost:
![ihost_RED-LED](https://github.com/VitorFrost/ha-operating-system/assets/5491480/e263c679-b8ba-44b9-b231-e1d62c23be12)

1. Install the AppDaemon from Settings --> Add-On --> Add-on Store
2. Configure it:
* Paste `yc1175-indicator` in the Python packages
* Paste `indicator-cli 4 --effect 0 ` to turn off the light or `indicator-cli 4 --effect 1 --rgb 0 0 255` for constant blue LED
3. Press `SAVE`
![image](https://github.com/VitorFrost/ha-operating-system/assets/5491480/5c027810-9e0f-4563-8e97-a3decef6154c)

4. On the Info page, make sure the Star on boot is ON!
![image](https://github.com/VitorFrost/ha-operating-system/assets/5491480/3d01680f-5878-4222-9b62-2e0606095e7e)
