# Vue tips



## Project structure
```
├── public/                    # 公共文件目录，静态资源，index.html 文件
│   └── favicon.ico            # 网站图标
├── src/                       # 源代码目录
│   ├── api/                   # API 请求相关代码
│   │   └── index.ts           # 定义并管理 API 请求
│   ├── assets/                # 静态资源 (图片、字体等)
│   │   └── logo.png           # 示例资源文件
│   ├── components/            # 组件目录
│   │   └── MyComponent.vue    # 示例 Vue 组件
│   ├── layouts/               # 页面布局
│   │   └── DefaultLayout.vue  # 默认布局组件
│   ├── plugins/               # 插件目录
│   │   └── element-plus.ts    # Element Plus 的按需引入和全局配置
│   ├── router/                # 路由相关代码
│   │   └── index.ts           # 路由配置文件
│   ├── store/                 # Vuex 或 Pinia 状态管理
│   │   └── index.ts           # 状态管理配置
│   ├── styles/                # 全局样式文件
│   │   ├── index.css          # 全局自定义 CSS 样式
│   │   ├── element-variables.scss  # Element Plus 样式变量自定义
│   └── views/                 # 页面视图
│       ├── Home.vue           # 首页视图
│       └── About.vue          # 关于页视图
├── tests/                     # 单元测试和集成测试
│   └── example.spec.ts        # 示例测试文件
├── .env                       # 环境变量配置文件
├── .eslintrc.js               # ESLint 配置文件 (代码规范)
├── .prettierrc.js             # Prettier 配置文件 (代码格式化)
├── tsconfig.json              # TypeScript 配置文件
├── package.json               # 依赖包管理
├── vite.config.ts             # Vite 配置文件 (或者 webpack.config.js)
└── README.md                  # 项目说明文件
```

* public/: 存放不需要 Webpack/Vite 处理的静态资源，如 index.html。
* src/: 主要的源码目录，包含了组件、路由、状态管理、API 等。
* api/: 用来管理所有后端接口请求，通常会使用 Axios 来与后端进行通信。
* components/: 共享组件目录，包含可以在多个页面复用的组件。
* layouts/: 布局组件，可以定义应用的整体框架结构（例如导航、页脚等）。
* router/: Vue Router 的配置文件，定义页面之间的路由关系。
* store/: 用来存放应用的全局状态，使用 Vuex 或 Pinia 管理状态。
* styles/: 全局样式文件夹，包含自定义的 CSS/SCSS 文件。
* views/: 视图页面目录，每个 .vue 文件对应一个页面。
* plugins/: 用于注册和配置全局插件，如 Element Plus 等。
* tests/: 测试相关的文件目录，可以包括单元测试和集成测试。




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