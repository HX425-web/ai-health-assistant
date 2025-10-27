<template>
  <div id="app">
    <router-view />
  </div>
</template>

<script setup>
// 这里可以放全局逻辑
</script>

<style>
/* 全局样式重置 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'PingFang SC', 'Helvetica Neue', Arial, sans-serif;
  background-color: #f5f5f5;
  color: #333;
  line-height: 1.6;
}

#app {
  min-height: 100vh;
}

/* 全局链接样式 */
a {
  text-decoration: none;
  color: inherit;
}

/* 全局按钮样式 */
button {
  font-family: inherit;
  cursor: pointer;
}

/* 全局输入框样式 */
input,
select,
textarea {
  font-family: inherit;
  font-size: inherit;
}
</style>
