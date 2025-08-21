<template>
  <div id="app">
    <div class="wrap">
      <h1>Calendar</h1> 


      <div class="langs">
        <button @click="setLang('ru')" :class="{ on: lang == 'ru' }">RU</button>
        <button @click="setLang('en')" :class="{ on: lang == 'en' }">EN </button>
      </div>


      <div class="box">
        <h3>{{ txt('title') }}</h3>
        <Calendar :language="lang" @date-selected="pickDate" />
      </div>

      <div v-if="picked" class="result">
        <h3>{{ txt('picked') }} : {{ picked }}</h3>
      </div>
    </div>
  </div>
</template>

<script>
import Calendar from './components/Calendar.vue';

export default {
  name: 'App',
  components: { Calendar },
  data() {
    return {
      picked: null,
      lang: 'ru'
    }
  },
  methods: {
    pickDate(date) {
      this.picked = date;
    },
    setLang(new_lang) {
      this.lang = new_lang;
    },
    txt(key) {
      const words = {
        ru: {
          title: 'Календарь',
          picked: 'Выбрано'
        },
        en: {
          title : 'Calendar',
          picked: 'Picked'
        }
      };
      return words[this.lang][key] || key;
    }
  }
}
</script>

<style>
#app {
  font-family: Arial; 
  color: #333;
  margin: 20px ;
} 

.wrap {
  max-width: 600px;
  margin: auto;
}

h1 {
  text-align: center;
}

.langs {
  text-align: center;
}

.langs button {
  padding: 5px 10px;
  border: 1px solid #ccc;
}

.langs button.on {
  background: blue ;
  color: white;
}

.box {
  margin: 20px;
  padding: 10px;
  background: #f0f0f0;
  text-align: center ;
}

.result {
  text-align: center;
  padding: 10px;
  background: #d0f0ff;
}
</style>