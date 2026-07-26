<template>
  <div class="glass-card ticker-card">
    <div class="ticker-wrapper">
      <div v-for="(item, index) in tickerItems" :key="index" class="ticker-item">
        <span>{{ item.text }}</span>
        <span style="color: var(--success-color); font-weight: bold;">[生成完成]</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const tickerItems = ref([
  {
    "text": "用户 136****2211 生成了阿那亚海边晚霞高级感朋友圈文案"
  },
  {
    "text": "用户 188****8890 生成了周五下班欢呼与小酌打卡自嘲短句"
  },
  {
    "text": "用户 131****5544 完成了 25 岁生日仪式感自述与首条自回复"
  },
  {
    "text": "用户 153****1120 生成了雨天咖啡馆慵懒惬意三行诗文案"
  },
  {
    "text": "用户 176****9922 取得了深夜加班提神咖啡朋友圈互动组句"
  }
]);
</script>
