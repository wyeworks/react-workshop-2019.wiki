# Creamos un nuevo proyecto

Desde una terminal,  ejecutamos el siguiente comando para generar una nueva react app:

```bash
npx create-react-app wye-trello
cd wye-trello
yarn start
```

Luego, visitamos `http://localhost:3000/ ` desde un navegador para ver nuestra aplicación, y deberíamos poder ver la siguiente pantalla:


![welcome-to-react](https://i.imgur.com/1OV8MIa.gif)

En la terminal donde corrimos el comando `yarn start`, podemos parar este proceso con CTRL+C y luego lo iniciamos de nuevo con `yarn start`

***

### Nuestro primer commit en Git

Usaremos Git para ir gestionando los cambios en el proyecto, haciendo commits individuales después de cada paso en el workshop. Antes de empezar a usarlo debemos configurarlo usando un nombre y cuenta de correo.

Para ello necesitamos movernos a una nueva pestaña en la consola, dado que la actual contiene el servidor. CTRL+SHIFT+T permite abrir una nueva pestaña en la consola.

Una vez allí ejecutamos lo siguiente:

```
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
```

`create-react-app` ya crea el repositorio `git` para la aplicación y le añade en un commit inicial todo lo necesario. Para chequear esto, podemos ejecutar

```
cd wye-trello
git log
```
Viendo así un commit con texto `Initial commit from Create React App`. 

[Siguiente: 2. Layout de la aplicación](https://github.com/wyeworks/react-workshop-2019/wiki/02-Layout-de-la-aplicaci%C3%B3n)