I have 2 method to get cpu temperature, one for linux and another for a RPi

## Linux method
used for dev in a linux computer, then chage for RPi boards

`import io`

`f = open("/sys/class/thermal/thermal_zone0/temp", "r")`
`t = f.readline ()`
`cputemp = float(t)/1000`

`print(cputemp)`

## RPi method

`from gpiozero import CPUTemperature `

`cpu = CPUTemperature()`

`print(cpu)`

