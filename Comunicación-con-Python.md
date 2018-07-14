Para lograr la comunicación entre el lenguaje de alto nivel y el DEMO, se utilizó el Bluetooth, el cual se debe habilitar en el puerto correspondiente dependiendo de la computadora:

``` Python
...
    bluetoothS = serial.Serial("COM6", 9600)
...
```

Se crea una clase llamada _comunication_, esta será el protocolo de comunicación implementado en el proyecto, en la cual se pasarán los valores del PWM y dirección del motor derecho y PWM y dirección del motor izquierdo hacia el CodeWarrior, y luego hacia el DEMOQE128.

![](https://github.com/AGV-G1USB/Firmware/blob/master/Protocolo%20de%20Comunicaci%C3%B3n.PNG)

En donde la variable PWM es quien dirá el valor de voltaje que se debe aplicar en el motor y la variable dirección dirá el sentido en que debe girar la rueda.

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