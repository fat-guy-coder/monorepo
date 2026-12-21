<template>
  <div>
    <img :src="GitCommand" loading="lazy" alt="git-command" class="git-command" />
  </div>
</template>
<script lang="ts" setup>
import GitCommand from '@/assets/image/git/git_concept.png'
</script>
<style scoped>
.git-command {
  width: 100%;
}

.tips {
  font-size: 12px;
  color: #999;
  text-align: center;
  margin: 10px;
}
</style>
