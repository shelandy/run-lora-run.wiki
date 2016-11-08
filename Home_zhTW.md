Welcome to the run-lora-run wiki!

# 為何這樣做？
* 愛地球 
* for fun 
* 顯示自己是真maker/hacker 而非嘴炮豬公
* IoT application for environment sensing such as in farming and gardening

# 需求
## 硬體
基本上需要一個無線電話+2個arduino而且話機上有mic 孔 ，我們可能需要產生440hz 的電話音頻 ，加上我們要的數位信號轉音頻合在一起（這邊是D->A)另一端做(A->D) 就成了（也許需要把440hz濾掉) 。

* a coreless phone with base station
  I use a V-tech 900MHz coreless phone, which may looks like [this ](https://goo.gl/photos/3y8sF4UpXBRUnvCh7) or [this one with LED for answering machine](https://goo.gl/photos/E2W2VLp1RV4qVJdk8)
* 2 arduinos (one for handset, one for base station)
* battery for phone's handset (I choose 18650 Lipo battery)

## 軟體需求

# Design goals
* 愈便宜愈好，我
* durance in working outdoor 希望能造福農家做農業偵測的無線網路傳輸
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

## software 實做細節
we may need to generate 440hz tone for phone，

### sender: superimpose the frequency cvorresponding to our digial data 

### receiver: after receing a long tune of frequency 440hz, doing A->D conversion
We may need filter out 440hz frquency at the base station
