Welcome to the Cell-Counter wiki!

Cell counter is an application that communicate with an Arduino broadcast via Bluetooth onboard. 

The Arduino collects a series byte signals in a certain amount of time from the sensor and send them as serial data to the mobile phone. The application wait to receive all data then plot them and use them for calculation. Regarding the bluetooth connection. There is no option to scan and choose a scannable device. The UUID and host name was hard-coded in the application as  "00001101-0000-1000-8000-00805F9B34FB" and "HC-05". Here is what we can improve.


<img src=https://github.com/WuhanMonkey/Cell-Counter/blob/master/cellcounter.png width=400 height=700 />


In the image above, it shows the application entry which is also the only fragment application has. It contains two button sand three text fields. 

The calibration button will calibrate the base value using the series data received from Arduino by taking the minimum value. 

The test button will calculate the sample value and cell concentration. It will also plot the data received by using current vs voltage. 

Any sensor questions and calculation formula should be direct to Xinhao Wang or Xiangfei Zhou. 
Any application questions should be direct to Chengpeng Hu.
