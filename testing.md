rails new . -n rails-demo -d postgresql -j webpack
rails new . -n rails-demo -d postgresql -j esbuild --skip-hotwire
rails new . -n rails-demo -d postgresql -j rollup --skip-hotwire

# esbuild + vuejs
rails new . -n rails-demo -d postgresql -j esbuild -c sass --skip-hotwire
yarn add vue@2.7.16 esbuild-vue vue-template-compiler

https://github.com/apeschar/esbuild-vue

esbuild needs a plugin to work with vue components.
and it seems that it only supports vue 2.
moreover, vue themselves recommend vite
https://vuejs.org/guide/scaling-up/tooling.html
https://v3-migration.vuejs.org/recommendations.html

rollup is also giving probklems to work. Needs https://github.com/vuejs/rollup-plugin-vue but thats abandonded in favor of vite. Doesnt build vue components with css. Then even without css, it throws errors at runtime.

# vite + vuejs
rails new . -n rails-demo -d postgresql --skip-hotwire --skip-javascript
https://vite-ruby.netlify.app/guide/
for devcontainers, for the vite dev server to work, configure hostname as 127.0.0.1 in the config/vite.json.

For ideas for organizing the "frontend" dir that vite_rails creates: Follow the template from https://github.com/vuejs/create-vue

https://dev.to/kevinluo201/use-viterails-to-use-vue-sfcsingle-file-component-vue-in-rails7-51bn