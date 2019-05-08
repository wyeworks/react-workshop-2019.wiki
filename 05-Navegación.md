Hasta este punto, toda la funcionalidad de nuestra aplicación se encuentra en una misma ruta, `/`. Dado que en los siguientes pasos del workshop estaremos agregando nuevas funcionalidades que van a requerir navegar hacia otras rutas, es conveniente agregar un router a nuestra aplicación que nos permita manejar esto.

## Instalamos react router dom

```bash
yarn add --dev react-router-dom
```

## Agregamos el router al componente principal

Editamos `src/App.js`, importando los módulos del router que precisaremos de aquí en más:

```jsx
  import React, { Component } from 'react';
  import Boards from './components/Boards';
  import { BrowserRouter, Route, Link, Switch } from 'react-router-dom';
``` 

Agregamos el componente `BrowserRouter`:

```jsx
// ######## Agregar: COMIENZO bloque
  <BrowserRouter>
// ######## Agregar: FIN bloque
    <div className="App-container">
      <div className="App-header">
        <a className="App-header-logo">
          <span className="App-header-logo-default"></span>
        </a>
      </div>
      <div className="App-content">
        <Boards/>
      </div>
    </div>
// ######## Agregar: COMIENZO bloque
  </BrowserRouter>
// ######## Agregar: FIN bloque
```

Agregamos la ruta principal para renderizar el componente Boards:

```jsx
<BrowserRouter>
  <div className="App-container">
    <header>
      <a>
        <span className="logo" />
      </a>
    </header>
    <main>
// ######## Agregar: COMIENZO bloque
     <Switch>
       <Route exact path='/' component={Boards}/>
     </Switch>
// ######## Agregar: FIN bloque
// ######## Quitar: COMIENZO bloque
     <Boards/>
// ######## Quitar: FIN bloque
    </main>
  </div>
</BrowserRouter>
```
 
Utilizamos el componente `Link`:

```jsx
    <header>
// ######## Quitar: COMIENZO bloque
      <a>
        <span className="logo" />
      </a>
// ######## Quitar: FIN bloque
// ######## Agregar: COMIENZO bloque
      <Link to="/">
        <span className="logo" />
      </Link>
// ######## Agregar: FIN bloque
    </header>
```

** OBS: `src/App.js` debería verse finalmente así:

```jsx
import React from 'react';
import Boards from './components/Boards';
import Board from './components/Board';
import NewBoard from './components/NewBoard';
import { BrowserRouter, Route, Link, Switch } from 'react-router-dom';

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
          </Switch>
        </main>
      </div>
    </BrowserRouter>
  );
}

export default App;
```

### Commit en git

```bash
git add -A
git commit -m "Navegacion"
```

***

[Siguiente: 6. Vista de un Board](https://github.com/wyeworks/react-workshop-2019/wiki/06-Vista-de-un-board)

```bash
# Agregar el remote si no se hizo antes
git remote add origin https://github.com/wyeworks/react-workshop-2018.git
git fetch origin
# Fin paso opcional

git reset --hard 208a64e
```