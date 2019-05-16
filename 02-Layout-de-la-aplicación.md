### Componente App

`create-react-app` nos generó un componente principal llamado App. Vamos a editar el mismo para definir el layout de nuestra aplicación. 

Editamos el archivo `src/App.js` para que se vea de la siguiente manera:

```jsx
import React, { Component } from 'react';

class App extends Component {
  render() {
    return (
      <div className="App-container">
        <header>
          <a>
            <span className="logo" />
          </a>
        </header>
        <main>
        </main>
      </div>
    );
  }
}

export default App;
```

***

### Agregamos estilos CSS

Vamos a ponerle un poco de color a nuestra aplicación agregando código CSS propio. Debemos reemplazar el código del archivo `src/index.css` con el archivo del mismo nombre disponible en el escritorio de la máquina virtual y [aquí](https://gist.githubusercontent.com/JavierM42/1afc8673978451cffa0eceafc342d7cc/raw/ce2f6d51bc93a2f3c80da4749b3f9f5c62cd588d/index.css).

Si todo funciona según lo esperado, visitando nuevamente `http://localhost:3000` deberíamos poder ver lo siguiente: 

![wye-trello-layout](https://i.imgur.com/MzJz25a.png)

### Commit en git

```bash
git add -A
git commit -m "Layout principal"
```

***

[Siguiente: 3.a Listado de boards](https://github.com/wyeworks/react-workshop-2019/wiki/03.a-Listado-de-boards)


----- 
### Check Point
Si se necesita "ponerse al día" con los pasos hasta este punto ejecutar los siguientes comandos:

```bash
# Agregar el remote si no se hizo antes
git remote add origin https://github.com/wyeworks/react-workshop-2019.git
git fetch origin
# Fin paso opcional

git reset --hard 8c5f38d
```