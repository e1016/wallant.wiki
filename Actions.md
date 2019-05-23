# 💫 actions

### create actions

define an actions node in Wallant instance

```js
import Wallant from 'wallant'

const store = new Wallant({
  state: {
    count: 0
  },
  actions: { // <- this are actions
    increment () {
      // ss === setState => true
      this.ss({
        count: count++
      })
    },
    incrementSomeTimes (number) {
      this.ss({
        count: count + number
      })
    }
  }
})
```

To dispatch just call it from store

```js
<Button onPress={ store.action.increment }/>

or

store.action.incrementSomeTimes(4)

or

store.dispatch('incrementSomeTimes', 4)
```
