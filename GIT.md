La idea es incorporar lentamente el uso de Git ya que es una herramienta muy utilizada en el mundo del desarrollo, más allá del lenguaje o parte de la aplicación en la que estemos trabajando, nos permite revertir cambios, generar versiones muy fácilmente y nos brinda herramientas que mejoran la calidad de nuestro código o aplicación, como pueden ser los `Pull Requests` o la facilidad para configurar un servidor de integración continua `CI`.

### Terminos comunes

| Término | Descripción |
| --- | --- |
| Repo | Repositorio, conjunto de código que define nuestro proyecto o una parte del mismo. |
| Repo Remoto | Copia de nuestro Repo en nuestro servidor de `Git` |
| Repo Local | Copia de nuestro Repo en nuestra pc o `Working Directory` |
| Branch | Una Rama de nuestro repositorio. |
| Commit | Cambio generado en nuestro codigo (lo mas atomico posible). |
| Working Directory | Carpeta local donde tenemos nuestro Repo. |
| Staging | Cambios en nuestro repo aun sin commitear. |

## Los siguientes comandos nos serán de gran ayuda

### Inicializamos un repo 
```sh
$ git init # listo, ya generamos un repositorio en nuestra carpeta local.
```

### Agregamos archivos a nuestro commit.
Los cambios que no agreguemos a nuestro repo no serán trackeados por nuestro manejador de versiones (Git)
```sh
$ git add --all # si queremos agregar todos los archivos a nuestro repo.
$ touch README.md # generamos el archivo `README.md` sin contenido.
$ git add README.md # agregamos solo el archivo `README.md` a nuestro repo.
```

### Generamos un nuevo Commit (Cometemos un cambio)
```sh
$ git commit # de este modo abrira nuestro editor por defecto con un mensaje preformateado.
$ git commit -m "nuestro mensaje de commit" # de este modo no abriremos el editor y commitearemos directamente con el mensaje pasado como parametro.
$ git commit -am # similiar al anterior pero agregando los cambios en `staging`
```

### Subimos cambios (si es que contamos con un repo remoto asociados)
```sh
$ git push origin master # pusheamos todos los cambios commiteados en el repo local `origin` branch `master`
```

### Listamos remotes asociados a nuestro repo local.
```sh
$ git remote show origin
```

### Bajamos cambios
```sh
$ git pull origin master # bajamos todos los cambios commiteados en el repo remoto `origin` branch `master`
```