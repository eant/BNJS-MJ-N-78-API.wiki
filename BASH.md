Tener un uso básico de la consola nos facilita ir entendiendo un poco mas de como funcionan algunos procesos, ya sea tanto del manejo de carpetas como podar hacer correcto uso de distintas herramientas que nos brinda la comunidad de open source y hasta quizás un poco más adelante automatizar algunos procesos programáticamente.

en Windows podemos utilizar los emuladores de consola ([Cmder](https://cmder.net/) o [Git Bash](https://gitforwindows.org/)) entre otros.


## Terminos Comunes

| Termino | Significado |
| ------ | ------ |
| $ | comunmente hace referencia a un comando de consola. |
| ~ | referencia a nuestra carpeta `home` |
| - | referencia a la variable `$OLDPWD` (la ruta anterior en la que estabamos parados) |

## Los siguientes comandos nos serán de gran ayuda

### cd (change directory)
```sh
$ cd ~ # nos posiciona en nuestra `home`
$ cd miCarpeta # nos posiciona en nuestra carpeta `miCarpeta` seguramente dentro de home (donde ya estabamos.)
$ cd ~/miCarpeta # nos posiciona en nuestra carpeta `miCarpeta` dentro de nuestra home :)
$ cd .. # nos posiciona un nivel por arriba de donde nos encontramos.
$ cd ../.. # nos posiciona dos niveles por arriba de donde nos encontramos.
$ cd - # nos posiciona en la carpeta que estabamos anteriormente.
```

### mkdir (make directory)
```sh
$ mkdir miDirectorio # creamos el directorio `miDirectorio`
$ mkdir miDirectorio1 miDirectorio2 miDirectorio3 # creamos los directorios `miDirectorio1, miDirectorio2 y miDirectorio3`
$ mkdir -p miDirectorio/miSubDirectorio/miSubSubDirectorio # creamos sub directorios
```

### touch (generar archivo vacio)
```sh
$ touch miArchivo # genero `miArchivo` sin contenido.
```

### rm (remove)
```sh
$ rm miArchivo # remuevo `miArchivo`
$ rm -rf miDirectorio # remuevo `miDirectorio` (necesito hacerlo de modo recursivo ya que es un directorio :)
```