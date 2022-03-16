<template>
  <v-app>
    <v-app-bar
      app
      color="primary"
      dark
    >
      Translate App using google API
    </v-app-bar>

    <v-main style="margin-top: 24px">
      <Translator/>
    </v-main>

    <v-footer style="background-color: blue;">
      <div class="footer center">
        Powered by Vue JS
      </div>
    </v-footer>
  </v-app>
</template>

<script>
import Translator from './components/Translator.vue';

export default {
  name: 'App',

  components: {
    Translator
  }
};
</script>

<style>
.footer{
  color: white;
  text-align: center;
}
.center{
  text-align: center;
}
</style>