<template>
  <div class="cal">
    <div class="top">
      <button @click="backMonth">&lt;</button>
      <h2>{{ month(current_month) }} {{ currentYear }}</h2>
      <button @click="nextMonth">&gt;</button>
    </div>


    <div class="week">
      <div v-for="d in weekDays" :key="d" >{{ d }}</div>
    </div>

    <div class="grid">
      <div v-for="i in startDay" :key="'e'+i" class="cell empty"></div>
      <div
        v-for="day in monthDays"
        :key="day"
        :class="{ cell: true, today: isToday(day), sel: selected == day }"
        @click="choose(day)"
      >
        {{ day }}
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Calendar',
  props: { language: { type: String, default: 'ru' } },
  data() {
    const now = new Date();
    return {
      current_month: now.getMonth(), 
      currentYear: now.getFullYear(),
      selected: null,
      now: now
    };
  },
  computed: {
    monthDays() {
      return new Date(this.currentYear, this.current_month + 1, 0).getDate();
    },
    startDay() {
      let fd = new Date(this.currentYear, this.current_month, 1).getDay();
      return fd == 0 ? 6 : fd -1;
    },
    weekDays() {
      return this.language == 'ru' ? ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс'] : ['Mo', 'Tu', 'We', 'Th', 'Fr', 'Sa', 'Su' ];
    }
  },
  methods: {
    backMonth() {
      this.current_month--;
      if (this.current_month < 0) {
        this.current_month = 11;
        this.currentYear --;
      }
      this.selected = null;
    },
    nextMonth() {
      this.current_month++;
      if (this.current_month > 11) {
        this.current_month = 0;
        this.currentYear++;
      }
      this.selected = null;
    },
    choose(day) {
      this.selected = day;
      let d = new Date(this.currentYear, this.current_month, day);
      let fmt = d.getFullYear() + '-' + (d.getMonth() + 1).toString().padStart(2, '0') + '-' + day.toString().padStart(2, '0');
      this.$emit('date-selected', fmt);
    },
    isToday(day) {
      return day == this.now.getDate() && this.current_month == this.now.getMonth() && this.currentYear == this.now.getFullYear();
    },
    month(idx) {
      const mons = {
        ru: ['Янв', 'Фев', 'Мар', 'Апр', 'Май', 'Июн', 'Июл', 'Авг', 'Сен', 'Окт', 'Ноя', 'Дек'],
        en: ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec']
      };
      return mons[this.language][idx] || 'Unknown';
    }
  }
};
</script>

<style scoped>
.cal {
  max-width: 300px;
  margin: auto;
  border: 1px solid #ddd;
  background: white;
}

.top {
  display: flex;
  justify-content: space-between;
  padding: 5px;
  background: blue;
  color: white ;
}

.top button {
  background: none;
  border: none;
  color: white;
  cursor: pointer;
}

.week {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  text-align: center;
  background: #eee;
}

.week div {
  padding: 5px ;
}

.grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  text-align: center;
}

.cell {
  padding: 10px;
  cursor: pointer;
}

.cell:hover {
  background: #ddf;
}

.empty {
  background: none !important;
}

.today {
  background: yellow ;
}

.sel {
  background: blue;
  color: white;
}
</style>