<script setup lang="ts">
definePage({
  meta: {
    allowAnonymous: true,
  },
});
</script>

<template>
  <div class="mt-5 text-center">
    <div class="flex justify-center">
      <BotList class="max-w-xl" />
    </div>
    <USeparator class="my-5" />
    <AppIcon class="my-5 sm:w-80 sm:h-80 w-64 h-64" />

    <h1 class="font-bold text-2xl sm:text-4xl mb-4 transition-all">
      欢迎使用 <AppText class="text-2xl! sm:text-4xl!" />
    </h1>
    <div>在这里控制你的量化交易机器人：看K线、看持仓、启停策略。</div>
    <USeparator class="my-5" />
    <p class="mb-2">
      需要帮助请看
      <a
        class="text-primary underline cursor-pointer"
        href="https://www.freqtrade.io/en/latest/"
        target="_blank"
      >
        Freqtrade 官方文档（本终端基于其开源项目，GPL-3.0）
      </a>
      .
    </p>

    <p class="mb-5">先模拟、后小额，风险自担 - <i>AI量化交易终端</i></p>
  </div>
</template>
