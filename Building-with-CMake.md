## Download arduino
    wget http://arduino.googlecode.com/files/arduino-0023.tgz -O tmp/arduino-0023.tgz
    sudo tar xvzf /tmp/arduino-0023.tgz -C /usr/local/share
    
## First setup download the softare
    mkdir -P ~/Projects
    cd ~/Projects
    git clone git://github.com/arktools/ardupilotone.git
    mkdir build
    cd build
    cmake .. -DCMAKE_ARDUI