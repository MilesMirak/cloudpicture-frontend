<template>
  <div id="MySpacePage">
    <p>加载中</p>
  </div>
</template>

<script setup lang="ts">
import { useRouter } from 'vue-router'
import { useLoginUserStore } from '@/stores/useLoginUserStore.ts'
import { listSpaceVoByPageUsingPost } from '@/api/spaceController.ts'
import { message } from 'ant-design-vue'
import { onMounted } from 'vue'

const router = useRouter()
const loginUserStore = useLoginUserStore()

const checkUserSpace = async () => {
  const loginUser = loginUserStore.loginUser
  //用户未登录，则跳转到登录页
  if (!loginUser?.id) {
    router.replace({ name: '/user/login' })
    return
  }
  //如果用户已经登录，会获取用户已创建空间
  const res = await listSpaceVoByPageUsingPost({
    userId: loginUser.id,
    current: 1,
    pageSize: 1,
  })
  if (res.data.code === 0) {
    //如果有，则进入第一个空间
    if (res.data.data?.records?.length > 0) {
      const space = res.data.data.records[0]
      router.replace(`/space/${space.id}`)
    }
    //如果没有，则跳转到创建空间页
    else {
      router.replace(`/add_space`)
      message.warn('您还未创建空间，请先创建空间')
    }
  } else {
    message.error('获取空间失败，请稍后重试,' + res.data.data)
  }
}

//加载时检查用户空间
onMounted(() => {
  checkUserSpace()
})
</script>

