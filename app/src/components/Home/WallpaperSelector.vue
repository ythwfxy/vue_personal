<template>
  <div :class="{ 'wallpaper-modal': true, 'wallpaper-show': visible }">
    <div class="com_close fixed-top" @click="$emit('close')"><i class="iconfont icon-guanbi" id="close5"></i></div>
    <div class="wallpaper-container">
      <div class="wallpaper-item" v-for="(wallpaper, index) in wallpapers" :key="index" @click="selectWallpaper(wallpaper)">
        <div class="thumb" :style="{ background: wallpaper.thumb }"></div>
        <span>{{ wallpaper.name }}</span>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'WallpaperSelector',
  props: {
    visible: {
      type: Boolean,
      default: false
    },
    wallpapers: {
      type: Array,
      default: () => []
    }
  },
  methods: {
    selectWallpaper(wallpaper) {
      this.$emit('select', wallpaper)
    }
  }
}
</script>

<style scoped>
/* 壁纸选择弹窗 */
.wallpaper-modal {
  width: 40%;
  z-index: 1000;
  display: none;
  position: fixed;
  height: 60%;
  right: 30%;
  background: rgb(0 0 0 / 25%);
  backdrop-filter: blur(10px);
  top: 20%;
  border-radius: 10px;
  padding: 20px;
  overflow: auto;
}

.wallpaper-show {
  display: block !important;
}

.wallpaper-container {
  display: flex;
  justify-content: space-around;
  flex-wrap: wrap;
  padding: 20px;
}

.wallpaper-item {
  width: 150px;
  margin: 10px;
  cursor: pointer;
  transition: transform 0.3s ease;
}

.wallpaper-item:hover {
  transform: scale(1.05);
}

.wallpaper-item .thumb {
  width: 100%;
  height: 100px;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  border-radius: 8px;
  margin-bottom: 5px;
}

.wallpaper-item span {
  display: block;
  text-align: center;
  font-size: 14px;
}

.com_close {
  top: 4px;
  right: 8px;
  font-size: 1.45rem;
  cursor: pointer;
  position: relative;
}

.fixed-top {
  position: fixed;
  top: 0;
  right: 8px;
  z-index: 1030;
}

.iconfont {
  font-family: "iconfont" !important;
  font-size: 16px;
  font-style: normal;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.icon-guanbi:before {
  content: "\eb6a";
}
</style>