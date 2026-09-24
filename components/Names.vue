<script setup lang="ts">
import { useLocalStorage } from "@vueuse/core";

const names = ["程希皓","董放","董奕涵","董子旸","方涵仪","傅政源","何梓萱","洪悦柠","黄韬洋","金楷雯","兰泫龙","郎亚臻","李俊贤","李子恒","厉卓轩","林律廷","刘健志","刘润泽","柳彦阳","卢科丞","陆婧怡","陆静姝","吕若水","吕哲韬","麦孜博","邵弘哲","盛倾宸","陶永凯","王俊皓","王述","王玟晓","王梓屹","吴佳倩","吴璟呈","吴依依","徐英博","徐宇恒","徐煜杰","徐梓皓","许宸瑀","许昕妤","颜赫","杨倾尘","叶宸齐","应筱妮","俞涵湛","郑心仪","朱镜文","朱纾瑶","朱则怿"];
const state = useLocalStorage<Record<string, number>>('names-state', Object.fromEntries(names.map(x=>[x,0])));
</script>

<template>
  <p class="grid grid-cols-10 gap-y-2 text-center opacity-100! bg-neutral-900/50 p-2">
    <span
      v-for="x in names"
      class="px-1 mx-1 transition-colors cursor-pointer"
      :class="state[x] === 2 ? 'bg-green text-white rounded-sm' : state[x] === 1 ? 'bg-blue text-white-rounded-sm' : 'text-neutral-500'"
      @click="state[x] = (state[x] + 1) % 3"
    >
      {{ x }}
    </span>
  </p>
</template>
