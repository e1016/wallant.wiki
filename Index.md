<h1 align="center">Welcome to the Wallant wiki!</h1>

<p align="center">
  <img src="https://i.imgur.com/M1JFh4j.png" width="200">
</p>

Wallant provides persistant, auto-validate, and predictable state container for React Native, it can be slower than Redux or React Context, we sacrificed speed for store maintainability. The main advantages of wallant are in its ease of use, and its ability to disconnect and reconnect from any component, integrating wallant in an existing project is much easier than integrating Redux or Context, getting rid of Wallant is also easy, due to that connects with the main components without modifying the or insert props, all the data exist outside the components, and are consumed directly from the store.

---

# Learn about...


### 📦 store (soon...)
All context from store, connect, consume and hooks.

---

### 📬 state (soon...)
About data, how mutate, and how consume

---

### 💾 persistant (soon...)
Data storage it's easy with Wallant

---

### 🛠 computed (soon...)
Take state data and expose as new data in the same state

---

### 👌 validate (soon...)
Break bad states, and avoid useless renders

-----

## Quick start

```js
/* store.js */

import Wallant from 'wallant'

const store = new Wallant({
  state: {
    count: 0
  },
  actions: {
    increment () {
      // ss === setState => true
      this.ss({
        count: count++
      })
    }
  }
})

```

```js
/* App.js */

// import React and React Native and stuffs
import store from './store'

class App extends Component {
  componentDidMount () {
    /*
    * Store takes component instance
    * and can update when store change
    */
    store.use(this)
  }
  render () {
    <View>

      <Text>Number is { store.state.count }</Text>
      
      <Button
        title="increment counter"
        onPress={ store.action.increment }/>

    </View>
  }
}

// styles, exports, and stuffs
```