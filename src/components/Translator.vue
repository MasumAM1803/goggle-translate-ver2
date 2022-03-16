<template>
  <v-card class="card">
    <v-snackbar v-model="snackbar" :timeout="timeout" color="red" top>
      Max 5000 Characters
    </v-snackbar>
    <v-snackbar v-model="snackbarempty" :timeout="timeout" color="red" top>
      Target Languages Can't be Empty
    </v-snackbar>
    <v-row>
      <v-col>
        <v-autocomplete
          v-model="sourceLanguage"
          :items="sourceLanguages"
          item-text="English"
          item-value="alpha2"
          outlined
          dense
          label="Source Language"
        >
        </v-autocomplete>
      </v-col>
      <v-col>
        <v-autocomplete
          v-model="targetLanguage"
          :items="targetLanguages"
          item-text="English"
          item-value="alpha2"
          outlined
          dense
          label="Target Language"
        >
        </v-autocomplete>
      </v-col>
    </v-row>
    <v-row>
      <v-col>
        <v-textarea
          :autoresize="{ minRows: 6, maxRows: 8 }"
          v-model="text"
          auto-grow
          counter
          :rules="rules"
          placeholder="Text Here"
        ></v-textarea>
      </v-col>
      <v-col>
        <v-textarea
          v-model="outputText"
          auto-grow
          readonly
          placeholder="Translation"
        ></v-textarea>
      </v-col>
    </v-row>
  </v-card>
</template>

<script>
export default {
  name: "InputTranslate",
  data() {
    return {
      sourceLanguage: "",
      targetLanguage: "",
      sourceLanguages: require("../assets/languages.json"),
      targetLanguages: require("../assets/languages.json"),
      rules: [(v) => v.length <= 5000 || "Max 5000 Characters"],
      text: "",
      outputText: "",
      snackbar: false,
      snackbarempty: false,
      timeout: 2000,
    };
  },

  updated() {
    if (this.sourceLanguage === "") {
      this.sourceLanguage = "auto";
    } else if (this.text === "") {
      this.outputText = "";
    } else if (this.text.length > 5000) {
      this.outputText = "";
      this.snackbar = true;
    } else {
      if (this.targetLanguage === "") {
        this.snackbarempty = true;
        return;
      }
      const apiDomain =
        "https://translate.googleapis.com/translate_a/single?client=gtx&dt=t&sl=" +
        this.sourceLanguage +
        "&tl=" +
        this.targetLanguage +
        "&q=" +
        this.text;

      let config = {
        method: "post",
        url: apiDomain,
      };
      this.axios(config)
        .then((response) => {
          var outputTemp = "";
          let translated = response.data[0];
          if (translated.length == 0) {
            this.outputText = "";
          } else {
            for (let index = 0; index < translated.length; index++) {
              outputTemp += translated[index][0];
              this.outputText = outputTemp;
            }
          }
        })
        .catch((error) => {
          console.log(error);
        });
    }
  },
};
</script>

<style>
.card {
  width: 1000px;
  max-width: 90vw;
  margin: auto;
  padding: 10px;
}
</style>