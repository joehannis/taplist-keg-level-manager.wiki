<h3>Parts List</h3>

| Part                         | Description       |        
| ---------------------------- | ----------------- |
| YF-S201C Flow Sensor           | I am using the YF-S201C flow sensor. They're reasonably accurate, very cheap and available around the world from AliExpress, Amazon etc. For precision, you could upgrade to Swissflow sensors.  |
| John Guest 1/4" BSP Female to 3/8          | For connecting your beer line to the flow sensor. Adjust based on the gauge of your beer line.  |
| Arduino Uno R3| For the sensor to work, you need a power pin, ground pin and an interrupt pin. The Arduino Uno has 2 interrupt pins so you will be able to run 2 flow sensors simultaneously. If you need more, you can upgrade to an Arduino Mega|
| Jumper cables | Cables to connect the flow sensor to the Arduino |

<h3>Requirements</h3>

**Please complete [Initial Setup](https://github.com/joehannis/taplist-keg-level-manager/wiki/Initial-Setup) before attempting this**

For this installation, you will need:

- Node.js (18+)
- npm
- Arduino IDE

<h3>Instructions</h3>

**Hardware**

A very simple circuit. Connect the yello wire to pin 2 on the Arduino, the red wire to the 5V pin and the black wire to the GND pin.

<img src="https://github.com/joehannis/taplist-keg-level-manager/blob/main/images/wiring.jpg" width=600/>

**Arduino**

- Connect your Arduino to your machine via USB then open the Arduino IDE

- Make sure your Arduino is selected in the drop down box at the top

- Select File >> Examples >> Firmata >> Standard Firmata

<img src="https://github.com/joehannis/taplist-keg-level-manager/blob/main/images/firmata.png" width=600/>

- Click the tick in the top left corner to verify, and then click the arrow to upload.

**Local Machine**

- On your machine, download this file and place it in a new directory: [flowOne.js](https://github.com/joehannis/taplist-keg-level-manager/blob/arduino/flowOne.js)

- Navigate to the new directory in terminal, and run `npm init -y` and then `npm install johnny-five`

- Now run `node flowOne.js disown &`

- If setup is a success, you will see this screen 

<img src="https://github.com/joehannis/taplist-keg-level-manager/blob/main/images/terminal.png" width=600 />

<h3>Multiple Sensors</h3>

Each sensor requires an interrupt pin. To add more sensors, connect the red wire to 5v and black wire to ground as before, then (for the Arduino Uno) connect the yellow wire to pin 3.

Download the [flowOne.js](https://github.com/joehannis/taplist-keg-level-manager/blob/arduino/flowOne.js) file again to the same directory, but this time rename it to `flowTwo.js`.

In the body of the file, change `flowPin` from `2` to `3`

<img src="https://github.com/joehannis/taplist-keg-level-manager/blob/main/images/flowPin.png" width=600 />

In a separate terminal window to the one running `flowOne.js`, run `node flowTwo.js & disown`.

Repeat for the amount of interrupt pins available on your device.









