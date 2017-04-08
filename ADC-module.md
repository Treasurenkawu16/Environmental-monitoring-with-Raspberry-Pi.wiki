The ADC module designed for this project uses an ADC component that allows multiple analogue inputs. The ADC module is powered by 5V supply. Therefore, a voltage translator is used to convert the voltage to 3.3V, which is compatible with RPI. A full list of the ADC module components is as follows:
* ADC chip: MCP3424 
* 2 transistors: BSS138
* 9 10K resistors
* 4 6.8K resistors
* 100nF capacitor
* 10uF capacitor
* 3 headers: address header, sensor input header, RPI header

A schematic of the ADC module can be seen below:
...

A PCB capture is shown:
![pcb_capture](https://cloud.githubusercontent.com/assets/26691991/24827909/d65eef40-1c4a-11e7-838a-8779d913807d.PNG)
