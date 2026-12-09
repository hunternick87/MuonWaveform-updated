# MuonWaveform

This program is used to get calibration data for the [CosmicWatch](http://www.cosmicwatch.lns.mit.edu/) muon detector.

It connects to a Keysight 33500B Series Waveform Generator and steps through a waveform with increasing amplitude and offset. At each step it reads data from the muon detector, saves it to a file for later analysis, and then changes the waveform on the generator and does it again.

## Why

The muon detector reports each event as an ADC value, but to know what those values actually mean you need to see how the detector responds to a known signal. That means sending it a pulse at one amplitude, collecting a bunch of readings, changing the amplitude, and repeating that over and over. Doing it by hand takes forever, so this program does it for you and puts the results in one file.

## My contribution

This was a solo project. I wrote all of the code and did the testing myself.

## Built with

- Node.js
- [serialport](https://serialport.io/) to read data from the detector's Arduino
- [node-ni-visa](https://www.npmjs.com/package/node-ni-visa) and NI-VISA to control the waveform generator
- SCPI commands to talk to the waveform generator
- [chalk](https://github.com/chalk/chalk) for colored console output

## What you need

Hardware:
- CosmicWatch muon detector (Arduino)
- Keysight 33500B Series Waveform Generator
- USB A to B cable for the waveform generator
- USB cable for the detector's Arduino

Software:
- Windows (the VISA library loads the Windows NI-VISA driver)
- [Node.js](https://nodejs.org/) (LTS) and npm
- [NI-VISA](https://www.ni.com/en/support/downloads/drivers/download.ni-visa.html), needed for automatic mode

The muon detector has to print its data exactly like this:
```cpp
Serial.println((String)count + " " + time_stamp+ " " + adc+ " " + sipm_voltage+ " " + measurement_deadtime+ " " + temperatureC);
```
This is the default print line for the muon detector. If yours is different you will need to change the code on the Arduino.

## Install

```bash
git clone https://github.com/hunternick87/MuonWaveform-updated.git
cd MuonWaveform-updated
npm install
```

The basic settings are asked for when the program starts. More advanced settings can be changed in [`src/constants.js`](src/constants.js):

| Setting | Default | What it does |
| --- | --- | --- |
| `serial_port` | `'COM3'` | The serial port the detector is on |
| `advanced_mode` | `false` | If `true`, also asks for the serial port and base ADC value when it starts |
| `first_adc` | `53` | The base ADC value of the detector |
| `main_file_type` | `'readable'` | Format of the summary file, `'readable'` or `'csv'` |
| `create_new_file_on_error` | `true` | If a data file can't be written to (like if it's open in Excel), write to a new file instead |

The address of the waveform generator is in [`src/visa.js`](src/visa.js). Change it to match your generator, you can find it in NI MAX or Keysight Connection Expert.

If you don't know what port the detector is on, run this to list all of them:
```bash
node src/test.js
```

## Running it

Plug in the detector and the waveform generator, then run:

```bash
npm start
```

It will ask you for:
1. If you want to clear the old data files (only if it finds some)
2. The starting amplitude and offset
3. How many counts to collect before changing the amplitude (default is 200)
4. If it should change the amplitude automatically
5. If automatic, how many cycles to run

### Automatic

In automatic mode the program controls the waveform generator through NI-VISA. When it starts it checks the generator's current amplitude and offset, and if they don't match what you entered it asks if you want to overwrite them.

Then it collects data from the detector until it hits the count you set, saves the average and standard deviation, and tells the generator to raise the amplitude by 2.2 mV and lower the offset by 0.2 mV. It keeps doing this until it has run the number of cycles you set.

### Manual

If you don't use automatic mode, it does the same thing but you change the waveform generator yourself. When it finishes collecting data for one setting it prints the next amplitude and offset to use, waits for you to set them on the generator, and then you press Enter to keep going.

### How it handles bad data

Any line that isn't data from the detector (like the Arduino's header) just gets printed to the console. It also throws out any reading where the ADC value is more than 30% higher than the last one. I did this because during testing I saw big one-time spikes, like the ADC going from 53 to over 700 and right back down to 53, which would mess up the averages. Thrown out readings don't count towards the total.

The count it uses is its own count of good readings, not the count from the muon detector.

## Output

While it runs it shows the current count and cycle:
```
\ Running - Count: 143, Cycle: [2/10]
```

It makes two kinds of files:
- `files/data-<amplitude>mV.csv` has every raw reading for that amplitude
- `main` is the summary, with one line for each amplitude

Here's what the summary looks like (the numbers are just an example):
```
cycle: [ adc average, adc standard deviation, amplitude, offset ]
2: [ avg: 61.4, sd: 3.2, amp: 20, offset: -1 ]
3: [ avg: 68.9, sd: 3.5, amp: 22.2, offset: -1.2 ]
```

And in csv mode:
```
cycle,adc average,adc standard deviation,amplitude,offset
2,61.4,3.2,20,-1
3,68.9,3.5,22.2,-1.2
```

## Testing

There aren't any automated tests since everything depends on the hardware. To check that it's set up right:

1. Run `node src/test.js` and make sure the detector's port shows up.
2. Open NI MAX and make sure the waveform generator shows up with the same address as in `src/visa.js`.
3. Run `npm start` in manual mode with a small count like 10, and check that a file shows up in `files/` and a line gets added to `main`.
4. Run it in automatic mode for 1 or 2 cycles and check that the amplitude on the generator changes.

## Links

### Keysight 33500B Series Waveform Generator
- [User manual](https://www.keysight.com/us/en/assets/9018-03290/user-manuals/9018-03290.pdf) (remote programming starts on page 231)
- [Product page](https://www.keysight.com/us/en/search.html/33500B)
- [ARB upgrade](https://www.keysight.com/us/en/support/335ARB1U/arb-upgrade-1-channel-33500b-series-waveform-generators.html)

### SCPI
- [Keysight SCPI intro](https://rfmw.em.keysight.com/spdhelpfiles/33500/webhelp/us/content/__I_SCPI/00%20scpi_introduction.htm)

### Arduino
- [Serial.read()](https://www.arduino.cc/reference/en/language/functions/communication/serial/read/)

### Examples
- [Keysight examples on GitHub](https://github.com/morgan-at-keysight)
- [VISA SCPI for JavaScript](https://github.com/Jorgen-VikingGod/visa32)
- [VISA SCPI for Matlab](https://github.com/gerardoRO/Keysight-Function-Generator)
- [serialib](https://github.com/imabot2/serialib)
