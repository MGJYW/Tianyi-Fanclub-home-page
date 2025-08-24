<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
const isMenuVisible = ref(false);
const isPortrait = ref(false);
let mediaQueryList;


const toggleMenu = () => {
    console.log('触发')
    isMenuVisible.value = !isMenuVisible.value;
    console.log('按钮被点击了')
};
const handleGlobalClick = (event) => {
    const navElement = event.target.closest('.dropdown-menu');
    console.log('全局点击事件触发，点击元素在菜单内部吗？', !!navElement);
    if (!navElement && isMenuVisible.value) {
        isMenuVisible.value = false;
    }
};

const handleOrientationChange = (e) => {
    isPortrait.value = e.matches;
};

onMounted(() => {
    // 全局点击事件监听器
    // document.addEventListener('click', handleGlobalClick);

    // 媒体查询监听器
    mediaQueryList = window.matchMedia('(orientation: portrait)');
    isPortrait.value = mediaQueryList.matches;
    mediaQueryList.addEventListener('change', handleOrientationChange);
});

onUnmounted(() => {
    // 移除所有监听器
    // document.removeEventListener('click', handleGlobalClick);
    if (mediaQueryList) {
        mediaQueryList.removeEventListener('change', handleOrientationChange);
    }
});
</script>
<template>
    <div v-if="isPortrait" class="menu-toggle-btn-background"></div>
    <a v-if="isPortrait" href="#" @click.prevent="toggleMenu" class="menu-toggle-btn">
        <span v-if="!isMenuVisible">
            <svg class="loading-icon" viewBox="0 0 100 100">
                <path class="segment segment-1" fill="none" stroke="currentColor" stroke-width="10"
                    stroke-linecap="round" d="M 50,5 A 45 45 0 0 1 93.3 50"></path>
                <path class="segment segment-2" fill="none" stroke="currentColor" stroke-width="10"
                    stroke-linecap="round" d="M 93.3,50 A 45 45 0 0 1 50 93.3"></path>
                <path class="segment segment-3" fill="none" stroke="currentColor" stroke-width="10"
                    stroke-linecap="round" d="M 50,93.3 A 45 45 0 0 1 6.7 50"></path>
            </svg>
        </span>
        <span v-else>
            <svg class="loading-icon" viewBox="0 0 100 100">
                <path class="segment segment-1" fill="none" stroke="currentColor" stroke-width="10"
                    stroke-linecap="round" d="M 50,5 A 45 45 0 0 1 93.3 50"></path>
                <path class="segment segment-2" fill="none" stroke="currentColor" stroke-width="10"
                    stroke-linecap="round" d="M 93.3,50 A 45 45 0 0 1 50 93.3"></path>
                <path class="segment segment-3" fill="none" stroke="currentColor" stroke-width="10"
                    stroke-linecap="round" d="M 50,93.3 A 45 45 0 0 1 6.7 50"></path>
            </svg>
        </span>
    </a>
    <nav class="dropdown-menu">

        <ul v-if="isPortrait" :class="['menu-list', { 'is-visible': isMenuVisible }]">
            <li><a href="#">LOGO</a></li>
            <li><a href="#">首页</a></li>
            <li><a href="#">关于我们</a></li>
        </ul>
        <ul v-else-if="!isPortrait" class="menu-list-desktop">
            <li><a href="#">首页</a></li>
            <li><a href="#">关于我们</a></li>
            <li><a href="#">我也不知道写什么了</a></li>
            <li><a href="#">就当这是一段很厉害的文字</a></li>
        </ul>
    </nav>
</template>
<style>
nav ul {
    display: flex;
    list-style: none;
}

nav {
    display: flex;
    list-style: none;
    color: aliceblue;
}

@media (orientation: portrait) {
    li {
        margin-top: 30px;
    }

    nav {
        max-height: 100vh;
        overflow: hidden;
    }

    .menu-list {
        flex-direction: column;
    }

    .menu-toggle-btn-background {
        top: 0;
        left: 0;
        width: 100vw;
        height: 75px;
        position: fixed;
        background-color: #2b2a2a;
        box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
    }

    /* 菜单容器样式 */
    .menu-list {
        margin: 0;
        padding: 0;
        /* 初始位置：将菜单移出视口左侧 */
        transform: translateX(-100%);

        /* 关键：设置过渡效果，让平移过程有动画效果 */
        transition: transform 0.4s ease-out;

        /* 确保菜单在隐藏时不会被看到，并脱离文档流 */
        position: fixed;
        top: 0;
        left: 0;
        height: 100vh;
        /* 让菜单占据整个屏幕高度 */
        width: 250px;
        /* 设置菜单的宽度 */
        background-color: #242424;
        color: aliceblue;
        z-index: 100;
        box-shadow: 4px 0px 8px rgba(0, 0, 0, 0.1);
    }

    /* 菜单显示时的状态 */
    .menu-list.is-visible {
        /* 最终位置：将菜单移回原始位置（0） */
        transform: translateX(0);
    }

    .menu-toggle-btn {
        display: inline-block;
        /* 调整大小，让它更大 */
        width: 50px;
        height: 50px;
        /* 让 SVG 颜色继承 a 标签的颜色 */
        color: #66ccff;
        position: fixed;
        top: 2vh;
        right: 5vw;
    }

    .loading-icon {
        /* 确保 SVG 撑满父容器 */
        width: 100%;
        height: 100%;
        /* 设置旋转中心为 SVG 的中心 */
        transform-origin: center;
    }

    .segment {
        transition: transform 0.3s ease;
    }

    .menu-toggle-btn:hover .loading-icon {
        color: #66ccff;
        animation: spin 1.5s linear infinite;
    }

    @keyframes spin {
        from {
            transform: rotate(0deg);
        }

        to {
            transform: rotate(360deg);
        }
    }

    @media (prefers-color-scheme: light) {
        .menu-list {
            background-color: #e4e4e4;
        }

        .menu-toggle-btn-background {
            background-color: #e4e4e4;
        }
    }
}

/* 在横向模式下，将导航菜单水平排列 */
@media (orientation: landscape) {
    li {
        margin-right: 20px;
    }

    .dropdown-menu {
        left: 0;
        top: 0;
        height: 60px;
        width: 100vw;
        margin: 0;
        padding: 0;
        position: fixed;
        background-color: #464646;
    }

    .menu-list-desktop {
        flex-direction: row;
        right: 2%;
        position: fixed;
    }

    @media (prefers-color-scheme: light) {
        .dropdown-menu {
            background-color: #e4e4e4;
        }
    }
}
</style>