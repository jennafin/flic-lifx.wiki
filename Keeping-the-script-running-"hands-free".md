# Running the script automatically on login
You may wish to set the script to run every time you log in (in case of power outage etc.)

## Raspberry Pi 3
On a raspberry pi, navigate to `~/.config/lxsession/LXDE-pi` 

    cd ~/.config/lxsession/LXDE-pi

Open the file named `autostart`.  

    sudo nano autostart

Before the `@xscreensaver` line add a new line with the following:

    @lxterminal --command "/home/pi/Documents/flic-lifx/start.sh"

Save the file and exit   
<kbd>ctrl</kbd> + <kbd>x</kbd>  
<kbd>y</kbd>  
<kbd>Enter</kbd>  

# Starting the script up automatically in case it stops
