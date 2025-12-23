<template>
  <div class="date-block">
    <div class="date-line">今天是： {{ fullDate }}</div>
  </div>
</template>

<script>
export default {
  name: "DateUtils",
  data() {
    return {
      now: new Date(),
      timer: null,
    };
  },
  computed: {
    fullDate() {
      return `${this.formatDate(this.now)} 星期${this.weekDay} ${
        this.formatTime(this.now)
      }`;
    },
    weekDay() {
      const map = ["日", "一", "二", "三", "四", "五", "六"];
      return map[this.now.getDay()];
    },
  },
  mounted() {
    this.timer = setInterval(() => {
      this.now = new Date();
    }, 1000);
  },
  beforeDestroy() {
    if (this.timer) {
      clearInterval(this.timer);
      this.timer = null;
    }
  },
  methods: {
    formatDate(date) {
      const pad = (num) => (num < 10 ? `0${num}` : `${num}`);
      const y = date.getFullYear();
      const m = pad(date.getMonth() + 1);
      const d = pad(date.getDate());
      return `${y}年${m}月${d}日`;
    },
    formatTime(date) {
      const pad = (num) => (num < 10 ? `0${num}` : `${num}`);
      const h = pad(date.getHours());
      const mi = pad(date.getMinutes());
      const s = pad(date.getSeconds());
      return `${h}:${mi}:${s}`;
    },
  },
};
</script>

<style scoped>
.date-block {
  width: 90%;
  margin: 32px auto 0;
  font-size: 32px;
  font-weight: 700;
  color: #1f1f1f;
  text-align: center;
}

.date-line {
  display: inline-block;
  padding: 8px 12px;
}
</style>
