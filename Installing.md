To install in a Raspberry Pi, follow [this link](https://github.com/yoriaantje-dev/intelligent-auto/wiki/Installing#installation-on-a-raspberry-pi) after having completed the steps below, in _General Installation_


## General installation
Start by installing all the dependencies or packages that Intelligent Auto will require, either download them yourself from [The Package-List](https://github.com/rsjudka/intelligent-auto/tree/develop#prerequisites) or copy-paste the command below:

```
sudo apt install alsa-utils cmake libboost-all-dev libusb-1.0.0-dev libssl-dev libprotobuf-dev protobuf-c-compiler protobuf-compiler libqt5multimedia5 libqt5multimedia5-plugins libqt5multimediawidgets5 qtmultimedia5-dev libqt5bluetooth5 libqt5bluetooth5-bin qtconnectivity5-dev pulseaudio librtaudio-dev librtaudio6 libkf5bluezqt-dev libtag1-dev -y
```

When installing and running on something different from an Raspberry Pi, or if you're planning on using the Qt video library instead of the OMX library consider installing the following packages aswell:

```
sudo apt install libgstreamer1.0-0 gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-doc gstreamer1.0-tools gstreamer1.0-x gstreamer1.0-alsa gstreamer1.0-gl gstreamer1.0-gtk3 gstreamer1.0-qt5 gstreamer1.0-pulseaudio -y
```

_The above commands were last updated on 29-4-20_

It is also recommended to fully update your system, to do this on a Raspberry Pi, run the following commands:

```
sudo su
apt-get update
apt-get upgrade -y
apt-get update
sudo apt full-upgrade -y
apt-get autoclean
apt-get autoremove
apt-get check
```

## Installation on a Raspberry Pi
To install Intelligent Auto, simply run the following commands:

```
sudo su
cd
cd /opt/vc/src/hello_pi/libs/ilclient
make
```

Then, once completed, run the following commands to install the current 'released' version:

```
sudo su
cd
cd /home/pi
git clone --recursive https://github.com/rsjudka/intelligent-auto.git intelligent-auto
cd /home/pi/intelligent-auto
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ../ -DRPI_BUILD=TRUE
make
```

Or, if you like, you can get the less-stable develop version. It's meant for testing, so you have a higher chance of running into issues, but you'll have more features at your disposal.

```
sudo su
cd
cd /home/pi
git clone -b develop --recursive https://github.com/rsjudka/intelligent-auto.git intelligent-auto-dev
cd /home/pi/intelligent-auto-dev
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ../ -DRPI_BUILD=TRUE
make
```
