# Vue tips

## Project structure

* assets: static files
* components: common vue components
* App.vue: root component

```html
<template>
...
</template>
<script>
...
</script>

<style>
...
</style>

```
* main.js: main entry

```js
import { createApp } from 'vue'
imprt App from './App.vue'

creatApp(App).mount('#app')

```
## Reference
* [vuejs](https://cn.vuejs.org/guide/introduction.html)
* [arco-design-vue](https://github.com/arco-design/arco-design-vue)