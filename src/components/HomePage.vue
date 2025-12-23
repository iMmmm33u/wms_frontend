<template>
  <div class="home-container">
    <h1 class="welcome">欢迎你！ {{ user.name || "" }}</h1>

    <div class="content">
      <h2 class="section-title">个人中心</h2>
      <el-descriptions
        class="user-card"
        :column="2"
        size="medium"
        border
      >
        <el-descriptions-item>
          <template slot="label">
            <i class="el-icon-s-custom"></i>
            账号
          </template>
          {{ user.no || "-" }}
        </el-descriptions-item>
        <el-descriptions-item>
          <template slot="label">
            <i class="el-icon-mobile-phone"></i>
            电话
          </template>
          {{ user.phone || "-" }}
        </el-descriptions-item>
        <el-descriptions-item>
          <template slot="label">
            <i class="el-icon-location-outline"></i>
            性别
          </template>
          <el-tag
            :type="isMale ? 'danger' : 'info'"
            effect="plain"
            disable-transitions
          >
            <i :class="isMale ? 'el-icon-male' : 'el-icon-female'"></i>
            {{ isMale ? "男" : "女" }}
          </el-tag>
        </el-descriptions-item>
        <el-descriptions-item>
          <template slot="label">
            <i class="el-icon-tickets"></i>
            角色
          </template>
          <el-tag type="success" disable-transitions>
            {{
              user.roleId === 0 || user.roleId === "0"
                ? "超级管理员"
                : user.roleId === 1 || user.roleId === "1"
                ? "管理员"
                : "用户"
            }}
          </el-tag>
        </el-descriptions-item>
      </el-descriptions>
    </div>

    <DateUtils />
  </div>
</template>

<script>
import DateUtils from "./DateUtils";

export default {
  name: "HomePage",
  components: { DateUtils },
  data() {
    return {
      user: {},
    };
  },
  computed: {
    isMale() {
      return this.user.sex === 1 || this.user.sex === "1";
    },
  },
  created() {
    const current = sessionStorage.getItem("CurUser");
    this.user = current ? JSON.parse(current) : {};
  },
};
</script>

<style scoped>
.home-container {
  padding: 32px 24px 48px;
  min-height: 100%;
  box-sizing: border-box;
  background: #f2f3f5;
}

.welcome {
  margin: 0 0 32px;
  font-size: 48px;
  font-weight: 800;
  color: #171717;
  text-align: center;
}

.content {
  width: 90%;
  margin: 0 auto;
}

.section-title {
  margin: 0 0 12px;
  font-size: 22px;
  font-weight: 700;
  color: #262626;
}

.user-card {
  background-color: #fff;
  padding: 8px;
  border-radius: 4px;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.03);
}
</style>
