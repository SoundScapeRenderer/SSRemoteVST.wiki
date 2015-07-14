## Installation

To install Ardour it is recommended to just clone the Ardour git repository from Github:

https://github.com/Ardour/ardour
```bash
git clone git@github.com:Ardour/ardour.git
```
First you have to check if there are any dependencies missing:

```bash
cd ardour
./waf configure
```

After solving the dependencies you, Ardour is ready to build:

```bash
./waf
```

After successfully building Ardour you can start Ardour:

```bash
cd gtk2_ardour
./ardev
```

There is also a very useful guide for the installation on Linux: http://ardour.org/building_linux.html

## Adding VST's

### Set up VST locations

To add the VST to Ardour you have to create some folders and add symbolic links to the VST and also export an environment variable:

```bash
sudo mkdir /usr/lib/lxvst
cd /usr/lib/lxvst
ln -s /path/to/vst.so vst.so

sudo mkdir /usr/local/lib/lxvst
cd /usr/local/lib/lxvst
ln -s /path/to/vst.so vst.so

export LXVST_PATH=/usr/local/lib/lxvst
```
Just put that export in to your ```.bashrc```.

### Add the VST in Ardour

Now start Ardour -> View -> Show Editor Mixer
Select a track -> right click in the blask part of the editor mixer (far left) -> New Plugin... -> Plugin Manager
Now Refresh the list and the VST should appear in the list
Select it -> Add -> Insert Plugin(s)

That should do the trick!