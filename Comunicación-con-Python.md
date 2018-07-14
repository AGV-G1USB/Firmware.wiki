Para lograr la comunicación entre el lenguaje de alto nivel y el DEMO, se utilizó el Bluetooth, el cual se debe habilitar en el puerto correspondiente dependiendo de la computadora:

``` Python
...
    bluetoothS = serial.Serial("COM6", 9600)
...
```



``` Python
def communication(pwm1, pwm2, direction1, direction2):
    pwm1 = int(pwm1)
    pwm2 = int(pwm2)
    com = "F " + str(pwm1) + " " + str(direction1) + " " + str(pwm2) + " " + str(direction2) + chr(13)
    print("COMUNICACIÓN: ", com)
    return com

...
    bluetoothS.close() 
```


#
[Regresar a la página anterior](https://github.com/AGV-G1USB/Firmware/wiki)