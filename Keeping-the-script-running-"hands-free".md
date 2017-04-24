## Running the script automatically on login
You may wish to set the script to run every time you log in (in case of power outage etc.)

### Raspberry Pi 3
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

## Starting the script up automatically in case it stops
We can use a cron job to ensure the script stays running at all times (in case script randomly stops).

### Raspberry Pi 3
Open up the crontab file

    crontab -e

Select an editor to edit the file in and scroll right down to the end and write this line:

    */30 * * * * DISPLAY=:0 /home/pi/Documents/flic-lifx/watcher.sh

Note the path in this line should go to the flic-lifx repo. I have mine in my Documents folder, you should edit this path accordingly. This will check that the server and client is running every thirty minutes and if it isn't, start it up again.
