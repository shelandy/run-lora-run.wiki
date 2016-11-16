# Welcome to the run-lora-run wiki!

[中文版請看此](./Home_zhTW)

# Why doing so?
* sustainable living style
* for fun 
* demonstrate being a maker/hacker, rather than a snob
* IoT application for environment sensing such as in farming and gardening

# erequirement
## hardware
* a coreless phone with base station
  I use a V-tech 900MHz coreless phone, which may looks like [this ](https://goo.gl/photos/3y8sF4UpXBRUnvCh7) or [this one with LED for answering machine](https://goo.gl/photos/E2W2VLp1RV4qVJdk8)
* 2 arduinos (one for handset, one for base station)
* battery for phone's handset 

## software

# Design goals
* as cheap as possible
* durance in working outdoor
* following to FCC/NCC regulation

# Design details
because the handset is smaller and comsume less power (3.6V VS 9V), I made the handset as collection station/sender and the base station as receiver.  

## hardware modification
### power supply
replace the powwer source by a 3.7v 18650 Li-po battery and batteery pack by rewiring the old 3.6V ni-cd batter pack contact. The inside of V-tech handset [could look like this]( https://goo.gl/photos/qgWHv5z1xbYGJ5jc6)

### analouge signal
* connect the Arduino's analoge and GND pins to handset's mic connection to bypass the mic
* connect the Arduino's digital pin to handset's
* connect the Arduino's digital pin to handset's

## software implementation 
we may need to generate 440hz tone for phone，

### sender: superimpose the frequency cvorresponding to our digial data 

### receiver: after receing a long tune of frequency 440hz, doing A->D conversion
We may need filter out 440hz frquency at the base station



