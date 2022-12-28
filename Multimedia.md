# Capture audio output

**Install tools:**
```
sudo apt install sox libsox-fmt-all
```

**Resolve output device:**
```
$ pacmd list-sinks | grep -e 'name:' -e 'index' -e 'Speakers'
  * index: 1
	name: <alsa_output.pci-0000_00_1f.3.analog-stereo>
		analog-output-speaker: Speakers (priority 10000, latency offset 0 usec, available: unknown)
```

**Record output and restart after silence of 3.0 sec:**
```
DEVICE="alsa_output.pci-0000_00_1f.3.analog-stereo"".monitor"
parec -d $DEVICE | sox -t raw -b 16 -e signed -c 2 -r 44100 - test.mp3 silence 1 0.1 3% 1 3.0 3% : newfile : restart
```
