## Agregamos el componente Board

Agregamos el componente Board mediante la creación del archivo `src/components/Board.js`. El contenido del archivo debería ser el siguiente:

```jsx
import React, { Component } from 'react';

class Board extends Component {
  render() {
    return (
      <div className="Board">
        <header>
          <h1>
            BoardId: {this.props.match.params.boardId}
          </h1>
        </header>
    );
  }
}

export default Board;
```

## Linkeamos el componente Board

Tenemos el nuevo componente Board. Ahora definiremos una ruta para renderizarlo.

Editamos el archivo `src/App.js` de la siguiente manera:

```jsx
  import React, { Component } from 'react';
  import Boards from './components/Boards';
  // ####### Agregar: COMIENZO bloque
  import Board from './components/Board';
  // ####### Agregar: FIN bloque
  import { BrowserRouter, Route, Link, Switch } from 'react-router-dom';
```

Y agregamos la ruta al componente:

```jsx
function App() {
  return (
    <BrowserRouter>
      <div className="App-container">
        <header>
          <Link to="/">
            <span className="logo" />
          </Link>
        </header>
        <main>
          <Switch>
            <Route exact path='/' component={Boards} />
            // ####### Agregar: COMIENZO bloque
            <Route path='/boards/:boardId' component={Board} />
            // ####### Agregar: FIN bloque
          </Switch>
        </main>
      </div>
    </BrowserRouter>
  );
}

export default App;
```

Luego, debemos agregar en el componente BoardTile (`src/components/BoardTile.js`) el módulo Link de react-router-dom, para habilitar la navegación desde el mismo hacia un board:

```jsx
  import React, { Component } from 'react';
  // ####### Agregar: COMIENZO bloque
  import { Link } from 'react-router-dom';
  // ####### Agregar: FIN bloque
```

Para finalizar, linkeamos hacia la vista del board:

```jsx
  render() {
    return (
      <li className="BoardTile">
        // ####### Quitar: COMIENZO bloque
        <a>
        // ####### Quitar: FIN bloque
        // ####### Agregar: COMIENZO bloque
        <Link to={`/boards/${this.props.id}`}>
          {this.props.name}
        </Link>
        // ####### Agregar: FIN bloque
        // ####### Quitar: COMIENZO bloque
        </a>
        // ####### Quitar: COMIENZO bloque
      </li>
    );
  }
```

Si ahora visitamos nuestra aplicación, e intentamos visitar un board en particular (haciendo click sobre él), el resultado debería ser el siguiente:

![boards-view](https://i.imgur.com/TTexmLB.png)
 
Ahí se debería observar `BoardId:` seguido del id de dicho board

### Commit en git

```bash
git add -A
git commit -m "Vista de un board"
```

***

[Siguiente: 7. Componentizar las listas](https://github.com/wyeworks/react-workshop-2019/wiki/07-Agregar-el-componente-ListTile)

```bash
# Agregar el remote si no se hizo antes
git remote add origin https://github.com/wyeworks/react-workshop-2019.git
git fetch origin
# Fin paso opcional

git reset --hard f83c9f0 -> CHANGE
```