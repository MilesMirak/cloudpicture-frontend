<template>
  <div>
    <a-modal v-model:open="visible" title="title" :footer="false" @cancel="closeModal">
      <h4>复制分析链接</h4>
      <a-typography-link copyable>
        {{ link }}
      </a-typography-link>
      <h4>手机扫码查看</h4>
      <div style="margin-bottom: 16px"/>
      <a-qrcode :value="link"/>
    </a-modal>
  </div>
</template>
<script lang="ts" setup>
import { ref } from 'vue'

interface Props{
  title: string;
  link: string;
}
const props = withDefaults(defineProps<Props>(), {
  title: '分享图片',
  link: 'https://www.codefather.cn'
})

//是否可见
const visible = ref<boolean>(false)

//打开弹窗
const openModal = () => {
  visible.value = true
}

const closeModal = () => {
  visible.value = false
}

//暴露函数给副组件
defineExpose({
  openModal,
})
</script>
