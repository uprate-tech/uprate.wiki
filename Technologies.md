This is a list of the technologies that we use and our ideal technologies that we want to use on projects.

* Google Suite
* Digital Ocean
* GIMP
* Inkscape
* HTML5
* SCSS/CSS3
* Vue/Vuetify
* React/Material-UI
* RUST-lang
* GO-lang
* R-lang
* PHP
* MySQL
* Mongo
* Magento 2
* Laravel
* NATS
* RabbitMQ
* Ionic Framework (may be replaced with Flutter/Dart)
* Mobile First Adobe XD Prototypes
* Linux (Fedora/Ubuntu/CentOS)
* Nginx
* Docker
* Google Analytics
* Webflow (investigate)

Methodologies

* Agile/Scrum
* The Sprint
* Timeboxing

# Vue/Vuetify

## Dependencies

#### Vue Command-Line-Interface (CLI)
```
npm install -g @vue/cli
```

## Setup

#### Create a new project
```
vue create -d -b <app-name>
```
**Note:** You can use `.` if you want to create the vue project in the current directory.

#### Install vue-router
```
npm install vue-router
```

#### Install vuetify
```
vue add vuetify
```

#### Enable PWA support
```
vue add pwa
```

## Template

Delete the following files:

* src/components/HelloWorld.vue

Create the following files:

* src/layouts/Main.vue
```
<template>
    <v-app>
        <v-navigation-drawer v-model="drawer" app>
            <v-list dense>
                <v-list-item link to="/">
                    <v-list-item-action>
                        <v-icon>home</v-icon>
                    </v-list-item-action>
                    <v-list-item-content>
                        <v-list-item-title>Home</v-list-item-title>
                    </v-list-item-content>
                </v-list-item>
                <v-list-item link to="/about">
                    <v-list-item-action>
                        <v-icon>help</v-icon>
                    </v-list-item-action>
                    <v-list-item-content>
                        <v-list-item-title>About</v-list-item-title>
                    </v-list-item-content>
                </v-list-item>
                <v-list-item link to="/something-that-does-not-exist">
                    <v-list-item-action>
                        <v-icon>warning</v-icon>
                    </v-list-item-action>
                    <v-list-item-content>
                        <v-list-item-title>Not Found Test</v-list-item-title>
                    </v-list-item-content>
                </v-list-item>
            </v-list>
        </v-navigation-drawer>

        <v-app-bar app color="primary" dark>
            <v-app-bar-nav-icon @click.stop="drawer = !drawer" />
            <v-toolbar-title class="pa-0 ma-auto text-center text-capitalize">todo</v-toolbar-title>
            <v-app-bar-nav-icon @click.stop="drawer = !drawer" style="visibility:hidden" />
        </v-app-bar>

        <v-content>
            <v-container class="fill-height" fluid>
                <v-row align="center" justify="center">
                    <v-col class="text-center">
                        <slot></slot>
                    </v-col>
                </v-row>
            </v-container>
        </v-content>
        <v-footer color="accent">
            <span class="white--text text-center ma-auto">&copy; 2020 Uprate Technologies (Pty) Ltd.</span>
        </v-footer>
    </v-app>
</template>

<script>
    export default {
        props: {
            source: String,
        },
        data: () => ({
            drawer: null,
        }),
    }
</script>
```

* src/pages/Home.vue
```
<template>
    <main-layout>
        <p>Welcome home</p>
    </main-layout>
</template>

<script>
    import MainLayout from '../layouts/Main.vue'
    export default {
        components: {
            MainLayout
        }
    }
</script>
```

* src/pages/About.vue
```
<template>
    <main-layout>
        <p>About us</p>
    </main-layout>
</template>

<script>
    import MainLayout from '../layouts/Main.vue'
    export default {
        components: {
            MainLayout
        }
    }
</script>
```

* src/pages/404.vue
```
<template>
    <main-layout>
        <p>Page Not Found</p>
    </main-layout>
</template>

<script>
    import MainLayout from '../layouts/Main.vue'
    export default {
        components: {
            MainLayout
        }
    }
</script>
```

* src/routes.js
```
import Vue from 'vue';
import VueRouter from 'vue-router';
import Home from "./pages/Home";
import About from "./pages/About";
import NotFound from "./pages/404";

Vue.use(VueRouter);

export default new VueRouter({
    routes: [
        { path: '/', component: Home },
        { path: '/about', component: About },
        { path: "*", component: NotFound }
    ]
});
```

Update the following files:

* src/public/index.html
```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width,initial-scale=1.0">
    <link rel="icon" href="<%= BASE_URL %>favicon.ico">
    <title><%= htmlWebpackPlugin.options.title %></title>
    <link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Roboto:100,300,400,500,700,900">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@mdi/font@latest/css/materialdesignicons.min.css">
    <link href="https://fonts.googleapis.com/css?family=Material+Icons" rel="stylesheet">
  </head>
  <body>
    <noscript>
      <strong>We're sorry but <%= htmlWebpackPlugin.options.title %> doesn't work properly without JavaScript enabled. Please enable it to continue.</strong>
    </noscript>
    <div id="app"></div>
    <!-- built files will be auto injected -->
  </body>
</html>
```

* src/App.vue
```
<template>
    <div>
        <router-view></router-view>
    </div>
</template>

<script>
    export default {
        name: 'app',
    }
</script>

<style lang="scss">
</style>
```

* src/main.js
```
import Vue from 'vue'
import vuetify from './plugins/vuetify';
import App from "./App";
import router from "./routes.js"
import './registerServiceWorker'

Vue.config.productionTip = false

new Vue({
    vuetify,
    router,
    render: h => h(App)
}).$mount('#app')
```

* src/plugins/vuetify.js
```
import Vue from 'vue';
import Vuetify from 'vuetify/lib';

Vue.use(Vuetify);

export default new Vuetify({
    theme: {
        themes: {
            light: {
                primary: '#1a61b6',
                secondary: '#347bd1',
                accent: '#398bee',
                error: '#b71c1c',
            },
        },
    },
});
```

## Run

```
npm run serve
```