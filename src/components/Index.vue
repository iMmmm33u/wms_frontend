<template>
  <el-container style="height: 100%; border: 1px solid #eee">
    <el-aside
      width="aside_width"
      style="height: 100vh;background-color: rgb(238, 241, 246); margin-left: -1px;"
    >
      <AsidePage :isCollapse="isCollapse"></AsidePage>
    </el-aside>

    <el-container style="height: 100%">
      <el-header style="text-align: right; font-size: 12px; height: 100%; border-bottom: rgba(168, 168, 168, 0.3) 1px solid;">
        <HeaderPage @doCollapse="doCollapse" :icon="icon"></HeaderPage>
      </el-header>

      <el-main style="height: 100%">
        <!-- <MainPage></MainPage> -->
        <router-view/>
      </el-main>
    </el-container>
  </el-container>
</template>
<script>
import AsidePage from "./AsidePage.vue";
import HeaderPage from "./HeaderPage.vue";

export default {
  name: "IndexPage",
  components: { AsidePage, HeaderPage },
  data() {
    return {
        isCollapse: false,
        aside_width: '200px',
        icon: 'el-icon-s-fold'
    }
  },
  methods: {
    doCollapse() {
        console.log(1111)

        this.isCollapse = !this.isCollapse
        if (!this.isCollapse) {
            this.aside_width = '200px'
            this.icon = 'el-icon-s-fold'
        } else {
            this.aside_width = '64px'
            this.icon = 'el-icon-s-unfold'
        }
    }
  }
};
</script>
<style scoped>
.el-header {
  /* background-color: #b3c0d1; */
  color: #333;
  line-height: 60px;
}

.el-main {
  padding: 5px;
}

.el-aside {
  color: #333;
}
</style>
