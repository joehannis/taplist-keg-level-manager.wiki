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

A very simple circuit. Connect the yellow wire to pin 2 on the Arduino, the red wire to the 5V pin and the black wire to the GND pin.

<img src="https://github.com/joehannis/taplist-keg-level-manager/blob/main/images/wiring.jpg" width=600/>

**Arduino**

- Connect your Arduino to your machine via USB then open the Arduino IDE

- Make sure your Arduino is selected in the drop down box at the top

- Select File >> Examples >> Firmata >> Standard Firmata

<img src="https://github.com/joehannis/taplist-keg-level-manager/blob/main/images/firmata.png" width=600/>

- Click the tick in the top left corner to verify, and then click the arrow to upload.

**Local Machine**

- On your machine, download this file and place it in a new directory: [flow.js](https://github.com/joehannis/taplist-keg-level-manager/blob/arduino/flow.js)

- Navigate to the new directory in terminal, and run `npm init -y` and then `npm install johnny-five`

- Now run `node flow.js disown &`

- If setup is a success, you will see this screen 

<img src="https://github.com/joehannis/taplist-keg-level-manager/blob/main/images/terminal.png" width=600 />

<h3>Multiple Sensors</h3>

Each sensor requires an interrupt pin. To add more sensors, connect the red wire to 5v and black wire to ground as before, then (for the Arduino Uno) connect the yellow wire to pin 3.

Download the [flow.js](https://github.com/joehannis/taplist-keg-level-manager/blob/arduino/flow.js).

In the body of the file, you can see blocks of code that include creating a variable that contain the flow sensor, and then running the code to track the liquid passing through, such as this below:

<img src="https://github.com/joehannis/taplist-keg-level-manager/blob/main/images/code-block.png" width=600 />

The number in the brackets at `Sensor.Digital()` is the interrupt pin you have the flow sensor connected to. You can copy and paste this code block in the file to add more flow sensors. Make sure when you do this that you change any variable names to `flowSensorTwo`, `flowSensorThree` etc etc. You also need to update the number in the brackets at `startTaplistUpdate()` to include the tap number on Taplist.io that you want this flow sensor to update.


<h3>Run at boot</h3>

In the same folder as your flow.js file, download this file: [checkArduinoAndStart.js](https://github.com/joehannis/taplist-keg-level-manager/blob/arduino/checkArduinoAndStart.js).

Run `npm install serialport`

With the Arduino connected via USB, run `lsusb` to find the vendorId and productId. In the example below the vendorId is `1d6b` and the productId is `0002`:

<img src="https://github.com/joehannis/taplist-keg-level-manager/blob/arduino/images/id.png" width=600 />

Insert these into the file you downloaded here:

<img src="https://github.com/joehannis/taplist-keg-level-manager/blob/main/images/id-code.png" width=600 />

Now you need to run `crontab -e`, and paste this in:

`@reboot /bin/bash -c "echo $(date) >> ~/flow/flow.log && node ~/flow/flow.js >> ~/flow/flow.log 2>&1"`

My code is stored in a folder called `flow`, but change the directory name accordingly.

Save the file and reboot. The script will run on every time you reboot and check to see if the Arduino is connected. If it isn't, it will check again every minute, and then execute the `flow.js` file once it is connected. Logs will be stored in `flow.log` within the same directory.











