# Python Program
***
In this proyect will use the python pySerial library
for conect via USB with arduino or compatible board

first, see [Serial port detection](https://github.com/defprintcode/BIOSINO/wiki/Serial-port-detection) wiki-page.

## Conexion

`import serial`  

` arduino = serial.Serial('COM2', baudrate='9600', timeout='1.0' `

## Send data
[ALERT] Serial comunication use binary lenguage for comunication so we need transform
all data in binary with `encode()` method

### String 
***
`arduino.write(str('string').encode())`