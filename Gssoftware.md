## Download QGroundControl
    mkdir -p ~/Projects
    git clone git://github.com/pixhawk/qgroundcontrol.git

## Install Debian Dependencies
    cd ~/Projects/qgroundcontrol
    ./autobuild.sh (select 3)
    qmake
    make
    