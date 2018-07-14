El proyecto fue elaborado principalmente utilizando el programa CodeWarrior V10.6 en conjunto con la herramienta Processor Expert, también se utilizó la herramienta de alto nivel _Python_.

En Código Implementado se encuentra el proyecto con todos los archivos necesarios para su revisión, simulación y replicación. Si bien se pueden hallar diversos archivos correspondientes a la programación de las funciones llamadas, los documentos de interés se encuentran en Sources, los cuales refieren a los archivos principales y de manejo de excepciones respectivamente.

Para leer y guardar los paquetes de datos que llegan desde Python, se realiza a través de la interrupción que ocurre cada vez que se recibe un paquete de datos en el microcontrolador, cmo se muestra en el código implementado a continuación:

``` C
AS1_RecvChar(&caracter1);	   // Se recibe caracter por carácter de lo que llega de la cámara.
	
	if (caracter1 == 'F' || bandera == 1){
		bandera = 1;
		data1[j] = caracter1;         // El valor se guarda en un arreglo.
		if(data1[j] == 13){          // Si el último caracter que se recibió es /r se deja de guardar el dato.
			u = j;
			j = 0;
			bandera = 0; 
		}	
		j++;
	}	
	estado = leer;
```

Una vez se tiene guardado en el arreglo, se procede a decodificar la información contenida en él, es decir, el encabezado, las direciones y PWM.

``` C
h = 0;
	if( data1[h] == 'F' && data1[h+1] == ' ' ){
		h = 2;
	} else if ( data1[h] == 'F' && data1[h+1] == 'F' ){
		h = 3; 
	}
	while(data1[h] != ' ' && r < 3){   // Guardamos en un arreglo el valor del PWM1.
		PWM1[r] = data1[h];
		r++;
		h++;
	}
		h++;
	while(data1[h] != ' ' && d < 1){   // Guardamos en un arreglo la dirección del PWM1.
		BIT1[d] = data1[h];
		d++;
		h++;
	}
		h++;
	while(data1[h] != ' ' && x < 3){   // Guardamos en un arreglo el valor del PWM2.
		PWM2[x] = data1[h];
		x++;
		h++;
	}
		h++;
	while(data1[h] != ' ' && y < 1){   // Guardamos en un arreglo la dirección del PWM2.
		BIT2[y] = data1[h];
		y++;
		h++;
	}
	// Se convierten a decimal los arreglos obtenidos.
	pwm1 = convertAsciiDec(PWM1, r);
	bit1 = convertAsciiDec(BIT1, d);
	pwm2 = convertAsciiDec(PWM2, x);
	bit2 = convertAsciiDec(BIT2, y);
	r = 0;
	d = 0;
	x = 0;
	y = 0;
	estado = accion;
```

#
[Regresar a la página anterior](https://github.com/AGV-G1USB/Firmware/wiki)