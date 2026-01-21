<template>
    <div class="wallpaper-selector" v-if="visible">
        <div class="wallpaper-selector-content">
            <div class="wallpaper-selector-header">
                <h3>选择壁纸</h3>
                <div class="close-btn" @click="close">&times;</div>
            </div>
            <div class="wallpaper-grid">
                <div 
                    v-for="(wallpaper, index) in wallpapers" 
                    :key="index"
                    class="wallpaper-item"
                    @click="selectWallpaper(wallpaper)"
                >
                    <img :src="wallpaper" :alt="`壁纸${index + 1}`" />
                </div>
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
            this.$emit('select', wallpaper);
        },
        close() {
            this.$emit('close');
        }
    }
}
</script>

<style scoped>
.wallpaper-selector {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.5);
    backdrop-filter: blur(5px);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 10000;
}

.wallpaper-selector-content {
    background: rgba(0, 0, 0, 0.8);
    backdrop-filter: blur(10px);
    border-radius: 10px;
    padding: 20px;
    width: 80%;
    max-width: 800px;
    max-height: 80%;
    overflow-y: auto;
}

.wallpaper-selector-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;
    padding-bottom: 10px;
    border-bottom: 1px solid rgba(255, 255, 255, 0.2);
}

.wallpaper-selector-header h3 {
    color: #efefef;
    margin: 0;
    font-size: 18px;
}

.close-btn {
    color: #efefef;
    font-size: 24px;
    cursor: pointer;
    transition: all 0.3s ease;
}

.close-btn:hover {
    transform: rotate(90deg);
    color: #fff;
}

.wallpaper-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
    gap: 15px;
}

.wallpaper-item {
    border-radius: 8px;
    overflow: hidden;
    cursor: pointer;
    transition: all 0.3s ease;
    border: 2px solid transparent;
}

.wallpaper-item:hover {
    transform: scale(1.05);
    border-color: #00ffff;
}

.wallpaper-item img {
    width: 100%;
    height: 100px;
    object-fit: cover;
    transition: all 0.3s ease;
}

.wallpaper-item:hover img {
    filter: brightness(1.2);
}
</style>