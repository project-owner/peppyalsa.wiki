### Introduction

**peppyalsa** is the ALSA plugin which sends VU Meter data to a named pipe. Any application written in any language can read that data from a named pipe and use it for its own purposes. The data doesn't depend on original audio signal format.

The plugin was based on [**pivumeter**](https://github.com/pimoroni/pivumeter) ALSA plugin which in turn was based 
on [**ameter**](http://laugeo.free.fr/ameter.html) plugin.

### Express Installation

The easiest way to use the plugin is to deploy binary and configuration files fetched from GitHub. First, clone this repository on your computer:
```
git clone https://github.com/project-owner/peppyalsa.git
```
Let's assume that command was executed in folder **/home/pi**. After cloning the folder **/home/pi/peppyalsa** will be created.

Copy plugin library **/home/pi/peppyalsa/libs/libpeppyalsa.so** to the folder **/usr/local/lib**:
```
cp /home/pi/peppyalsa/libs/libpeppyalsa.so /usr/local/lib/
```
Copy the default ALSA configuration file **asound.conf** to the **/etc** folder:
```
sudo cp /home/pi/peppyalsa/alsa-config/asound.conf /etc
```
That's it. After completing these steps you can start using **peppyalsa** plugin for example by running any audio player:
```
aplay -D peppyalsa /usr/share/sounds/alsa/Side_Left.wav
```
The plugin will send VU Meter signal to the named pipe with default name **/home/pi/myfifo**. The name can be changed in the plugin settings in ALSA configuration file **asound.conf**.

### Expert Installation
Another way of using **peppyalsa** plugin is to compile plugin source files and use deployment scripts.

As in the Express installation clone GitHub repository first (from /home/pi folder):
```
git clone https://github.com/project-owner/peppyalsa.git
cd peppyalsa
```
Install dependencies:
```
sudo apt-get install build-essential autoconf automake libtool libasound2-dev libfftw3-dev
```
Run the following commands to generate the Makefile:
```
aclocal && libtoolize
autoconf && automake --add-missing
```
Compile the source files (ignore the warnings if any):
```
./configure && make
```
To install the library **libpeppyalsa.so** in **/usr/local/lib** and ALSA config file in **/etc** run command:
```
sudo make install
```

### Configuration
The plugin has several configuration parameters in file **asound.conf** or **.asoundrc**. Here is example of the default parameters:
```
pcm_scope.peppyalsa {
        type peppyalsa
        decay_ms 500
        fifo_vu_name "/home/pi/myfifo"
        fifo_vu_max_value 100
        fifo_vu_resampler 1
        show_tty_vu_meter 0
}
```
* **type** - this is required parameter and it should always be **peppyalsa**
* **decay_ms** - this is optional parameter. It defines the time for changing signal from minimum (0) to maximum (32767). That affects the smoothness of the VU Meter. In most cases **500** should work fine.
* **fifo_vu_name** - this is optional parameter which can be used to define different named pipe name. If this parameter was not defined then the plugin will use the default name **/home/pi/myfifo**.
* **fifo_vu_max_value ** - this is optional parameter. It will define the maximum value of the VU Meter signal. If parameter was not defined then the value will be changing from 0 to 32767.
* **fifo_vu_resampler** - this is optional parameter which defines how often VU Meter signal will be sent to the named pipe. The value **1** means that each incoming signal will be sent to the pipe. The value **2** will cause sending every second incoming signal and so on.
* **show_tty_vu_meter** - this is optional parameter. If this parameter is **1** then VU Meter will be displayed in the window where playback was started. The VU Meter will be displayed using ASCII characters hence no graphical context is required (e.g. putty). That meter can be helpful during debugging.
 
### Usage
Whenever audio player starts a playback the **peppyalsa** plugin starts sending VU Meter signal to the named pipe. In order to see the values which plugin sends to the named pipe the property **show_tty_vu_meter** can be set to "1". In this case the plugin will start ASCII VU Meter in the current terminal. The VU Meter will be visible only when there is reader on the other end of the named pipe.

There is also small pipe reader program written in **C** which can be used to learn the logic of reading data from the pipe. It also shows ASCII VU Meter but on receiving side. First, compile the program:
```
cd /home/pi/peppyalsa/src
gcc peppyalsa-client.c -o peppyalsa-client
```
Run the program:
```
./peppyalsa-client
```
The following image shows writer (ALSA plugin) and reader (peppyalsa-client) at the same time:

<p align="center">
[[https://raw.githubusercontent.com/project-owner/peppyalsa/master/example.png|alt=example]]
</p>

### Data format in the pipe

The plugin always sends the signal for two channels to the named pipe even if the signal is mono. The maximum value in each channel is 32767 (can be reduced using parameter **fifo_vu_max_value**). Therefore two bytes are used for each channel. The signal in pipe is the stream of bytes. The first byte in the stream is the low byte of the **LEFT** channel. The second byte is the high byte of the **LEFT** channel. The third byte is the low byte of the **RIGHT** channel. And the fourth byte is the high byte of the **RIGHT** channel. And so on...
