## Download QGroundControl
    mkdir -p ~/Projects
    git clone git://github.com/pixhawk/qgroundcontrol.git

## Install Debian Dependencies
    cd ~/Projects/qgroundcontrol
    ./autobuild.sh (select 3)
    qmake
    make
    
## Start QGroundControl
   cd ~/Projects/qgroundcontrol
   ./release/qgroundcontrol

## Connect Autopilot
1. Click connect link.
1. Select port of FTDI cable.
1. Select emit heartbeat option.
