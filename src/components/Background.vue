<template>
  <div :class="store.backgroundShow ? 'cover show' : 'cover'">
    <div class="bg-motion">
      <img
        v-show="store.imgLoadStatus"
        :src="bgUrl"
        class="bg"
        alt="cover"
        @load="imgLoadComplete"
        @error.once="imgLoadError"
        @animationend="imgAnimationEnd"
      />
    </div>
    <div class="ambient" aria-hidden="true">
      <span class="orb orb-sun" />
      <span class="orb orb-rose" />
      <span class="orb orb-blue" />
      <span v-for="index in 12" :key="index" class="dust" :style="dustStyle(index)" />
    </div>
    <div :class="store.backgroundShow ? 'gray hidden' : 'gray'" />
    <Transition name="fade" mode="out-in">
      <a
        v-if="store.backgroundShow && store.coverType != '3'"
        class="down"
        :href="bgUrl"
        target="_blank"
      >
        下载壁纸
      </a>
    </Transition>
  </div>
</template>

<script setup>
import { mainStore } from "@/store";
import { Error } from "@icon-park/vue-next";

const store = mainStore();
const bgUrl = ref(null);
const imgTimeout = ref(null);
const emit = defineEmits(["loadComplete"]);

const dustStyle = (index) => ({
  "--dust-size": `${2 + (index % 3)}px`,
  left: `${4 + ((index * 17) % 91)}%`,
  bottom: `${-8 + ((index * 7) % 18)}%`,
  opacity: 0.28 + (index % 5) * 0.1,
  animationDelay: `${-index * 1.7}s`,
  animationDuration: `${16 + (index % 6) * 3}s`,
});

// 壁纸随机数
// 请依据文件夹内的图片个数修改 Math.random() 后面的第一个数字
const bgRandom = Math.floor(Math.random() * 10 + 1);

// 更换壁纸链接
const changeBg = (type) => {
  if (type == 0) {
    bgUrl.value = `/images/background${bgRandom}.jpg`;
  } else if (type == 1) {
    bgUrl.value = "https://api.dujin.org/bing/1920.php";
  } else if (type == 2) {
    bgUrl.value = "https://api.vvhan.com/api/wallpaper/views";
  } else if (type == 3) {
    bgUrl.value = "https://api.vvhan.com/api/wallpaper/acg";
  }
};

// 图片加载完成
const imgLoadComplete = () => {
  imgTimeout.value = setTimeout(
    () => {
      store.setImgLoadStatus(true);
    },
    Math.floor(Math.random() * (600 - 300 + 1)) + 300,
  );
};

// 图片动画完成
const imgAnimationEnd = () => {
  console.log("壁纸加载且动画完成");
  // 加载完成事件
  emit("loadComplete");
};

// 图片显示失败
const imgLoadError = () => {
  console.error("壁纸加载失败：", bgUrl.value);
  ElMessage({
    message: "壁纸加载失败，已临时切换回默认",
    icon: h(Error, {
      theme: "filled",
      fill: "#efefef",
    }),
  });
  bgUrl.value = `/images/background${bgRandom}.jpg`;
};

// 监听壁纸切换
watch(
  () => store.coverType,
  (value) => {
    changeBg(value);
  },
);

onMounted(() => {
  // 加载壁纸
  changeBg(store.coverType);
});

onBeforeUnmount(() => {
  clearTimeout(imgTimeout.value);
});
</script>

<style lang="scss" scoped>
.cover {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  transition: 0.25s;
  z-index: -1;
  overflow: hidden;
  isolation: isolate;

  &.show {
    z-index: 1;
  }

  .bg-motion {
    position: absolute;
    inset: -2%;
    animation: background-drift 30s ease-in-out 1.2s infinite alternate;
    will-change: transform;
  }

  .bg {
    width: 100%;
    height: 100%;
    object-fit: cover;
    backface-visibility: hidden;
    filter: blur(20px) brightness(0.3);
    transition:
      filter 0.3s,
      transform 0.3s;
    animation: fade-blur-in 0.8s cubic-bezier(0.25, 0.46, 0.45, 0.94) forwards;
    animation-delay: 0.45s;
  }

  .ambient {
    position: absolute;
    inset: -12%;
    z-index: 1;
    pointer-events: none;
    overflow: hidden;
    opacity: 0.72;
    transition: opacity 1.5s ease;
    mix-blend-mode: screen;

    .orb {
      position: absolute;
      border-radius: 50%;
      filter: blur(70px);
      will-change: transform, opacity;
    }

    .orb-sun {
      width: 42vw;
      height: 42vw;
      left: -8vw;
      bottom: -20vw;
      background: rgba(255, 166, 92, 0.3);
      animation: warm-breathe 14s ease-in-out infinite alternate;
    }

    .orb-rose {
      width: 34vw;
      height: 34vw;
      right: 4vw;
      top: -18vw;
      background: rgba(244, 147, 157, 0.2);
      animation: quiet-float 22s ease-in-out infinite alternate;
    }

    .orb-blue {
      width: 30vw;
      height: 30vw;
      right: 18vw;
      bottom: -20vw;
      background: rgba(119, 176, 214, 0.14);
      animation: quiet-float 27s ease-in-out 2s infinite alternate-reverse;
    }

    .dust {
      --dust-size: 3px;
      position: absolute;
      width: var(--dust-size);
      height: var(--dust-size);
      border-radius: 50%;
      background: rgba(255, 235, 210, 0.76);
      box-shadow: 0 0 12px rgba(255, 208, 162, 0.72);
      animation: dust-rise 18s linear infinite;
    }

  }

  .gray {
    opacity: 1;
    position: absolute;
    left: 0;
    top: 0;
    width: 100%;
    height: 100%;
    z-index: 2;
    background-image:
      linear-gradient(120deg, rgba(24, 16, 28, 0.16), rgba(31, 18, 22, 0.04) 55%, rgba(9, 12, 25, 0.2)),
      radial-gradient(circle at 20% 80%, rgba(255, 166, 105, 0.12), transparent 42%),
      radial-gradient(rgba(0, 0, 0, 0) 0, rgba(0, 0, 0, 0.48) 100%);

    transition: 1.5s;
    &.hidden {
      opacity: 0;
      transition: 1.5s;
    }
  }

  &.show .ambient {
    opacity: 0.18;
  }

  .down {
    z-index: 3;
    font-size: 16px;
    color: white;
    position: absolute;
    bottom: 30px;
    left: 0;
    right: 0;
    margin: 0 auto;
    display: block;
    padding: 20px 26px;
    border-radius: 8px;
    background-color: #00000030;
    width: 120px;
    height: 30px;
    display: flex;
    justify-content: center;
    align-items: center;
    &:hover {
      transform: scale(1.05);
      background-color: #00000060;
    }
    &:active {
      transform: scale(1);
    }
  }
}

@keyframes background-drift {
  0% {
    transform: scale(1.04) translate3d(-0.7%, -0.4%, 0);
  }
  100% {
    transform: scale(1.1) translate3d(1.2%, 0.8%, 0);
  }
}

@keyframes warm-breathe {
  from {
    opacity: 0.55;
    transform: scale(0.9) translate3d(-3%, 2%, 0);
  }
  to {
    opacity: 0.95;
    transform: scale(1.16) translate3d(7%, -5%, 0);
  }
}

@keyframes quiet-float {
  from {
    opacity: 0.42;
    transform: translate3d(-4%, -3%, 0) scale(0.92);
  }
  to {
    opacity: 0.82;
    transform: translate3d(9%, 8%, 0) scale(1.12);
  }
}

@keyframes dust-rise {
  0% {
    transform: translate3d(0, 8vh, 0) scale(0.7);
    opacity: 0;
  }
  18% {
    opacity: 0.7;
  }
  82% {
    opacity: 0.4;
  }
  100% {
    transform: translate3d(2vw, -112vh, 0) scale(1.15);
    opacity: 0;
  }
}

@media (prefers-reduced-motion: reduce) {
  .cover {
    .bg-motion,
    .ambient .orb,
    .ambient .dust {
      animation: none !important;
    }
  }
}
</style>
