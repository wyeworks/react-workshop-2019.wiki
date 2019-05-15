## Obtenemos la información del board de la API

Inicializamos el estado del componente `src/components/Board.js`, el cual va a tener el nombre del board y sus listas asociadas:

```jsx
import React, { Component } from 'react';

class Board extends Component {
  // ####### Agregar: COMIENZO bloque
  constructor(props) {
    super(props);
    this.state = { name: "", lists: [] };
    this.boardId = this.props.match.params.boardId;
  }
  // ####### Agregar: FIN bloque
  
  render() {
    return (
      ...
 ```

Luego, obtenemos la información del board desde nuestra API, y actualizamos el estado del componente:

```jsx
class Board extends Component {
  constructor(props) {
    super(props);
    this.state = { name: "", lists: [] };
    this.boardId = this.props.match.params.boardId;
  }

  // ####### Agregar: COMIENZO bloque
  componentDidMount() {
    fetch(`/boards/${this.boardId}`)
      .then(res => res.json())
      .then((board) => {
        this.setState({
          name: board.name,
          lists: board.lists
        });
    });
  }
  // ####### Agregar: FIN bloque

  render() {
    return (
      ...
```

Sustituímos el nombre del board utilizando el estado que seteamos previamente a partir de la API

```jsx
  render() {
    return (
      <div className="Board">
        <header>
          <h1>
          // ####### Sustituir:
            BoardId: {this.props.match.params.boardId}
          // ####### Por:
            {this.state.name}
          </h1>
        </header>
```

## Agregamos el componente ListTile

Creamos el archivo `src/components/ListTile.js`, cuyo contenido debería ser el siguiente:

```jsx
import React, { Component } from 'react';

class ListTile extends Component {
  render() {
    return (
      <div className="ListTile">
        <div className="ListTile-content">
          <h2>
            {this.props.name}
          </h2>
          <ol>
            {
              this.props.cards.map((card) => {
                return (
                  <li key={card.id}>
                    {card.text}
                  </li>
                )
              })
            }
          </ol>
          <div>Add a card…</div>
        </div>
      </div>
    );
  }
}

export default ListTile;
```

## Invocamos el componente ListTile

Editamos el archivo `src/components/Board.js`, invocando el componente. Para esto, primero debemos importarlo:

```jsx
  import React, { Component } from 'react';
  // Agregar linea:
  import ListTile from './ListTile';
```

Y luego, lo invocamos, pasándole el nombre de cada board en particular:

```jsx
  ...
  render() {
    return (
      <div className="Board">
        <header>
          <h1>
            {this.state.name}
          </h1>
        </header>
        // ####### Agregar: COMIENZO bloque
        <ul>
          {
            this.state.lists.map((list) => {
              return (
                <ListTile
                  key={list.id}
                  id={list.id}
                  name={list.name}
                  boardId={this.boardId}
                  cards={list.cards}
                />
              );
            })
          }
        </ul>
        // ####### Agregar: FIN bloque
      </div>
    );
  }
```

Probamos en el browser:

![wye-trello-board-lists](https://i.imgur.com/aSDqx1m.png)

### Commit en git

```bash
git add -A
git commit -m "Agregamos el componente ListTile"
```

[Siguiente: 7.b Agregar formulario de creación de cards](https://github.com/wyeworks/react-workshop-2019/wiki/07.b-Formulario-de-creaci%C3%B3n-de-cards)

```bash
# Agregar el remote si no se hizo antes
git remote add origin https://github.com/wyeworks/react-workshop-2019.git
git fetch origin
# Fin paso opcional

git reset --hard 9be12ea
```