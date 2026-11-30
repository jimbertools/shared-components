# @jimber/shared-components

## Compact tables

Set `compact` to reduce header and cell padding. It also applies to linked cells and the empty message.

```vue
<Table :headers="headers" :data="rows" compact />
```

Compact tables use `px-3 py-2`. Without this option, headers keep `px-6 py-3` and cells keep `px-6 py-4`.

## Project setup
```
yarn install
```

### Compiles and hot-reloads for development
```
yarn serve
```

### Compiles and minifies for production
```
yarn build
```

### Lints and fixes files
```
yarn lint
```

### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/).
