<template>
  <el-form class="audit-recipient-selector" label-position="top">
    <el-form-item label="审核人">
      <el-select
        v-model="auditorValues"
        multiple
        collapse-tags
        clearable
        filterable
        placeholder="请选择审核人"
        @change="handleAuditorChange"
      >
        <el-option
          v-for="user in userPageList"
          :key="user.userNo"
          :label="user.userName"
          :value="user.userNo"
        />
      </el-select>
    </el-form-item>

    <el-form-item label="主送人">
      <el-cascader
        v-model="recipientValues"
        :options="userPageListMail"
        :props="{ multiple: true }"
        clearable
        filterable
        placeholder="请选择主送人"
      />
    </el-form-item>
  </el-form>
</template>

<script setup>
import { reactive, ref } from 'vue'

const userPageList = [
  { userNo: '80346688', userName: '陶雨荷' },
  { userNo: '80346689', userName: '李献雷' },
  { userNo: '80346690', userName: '王小明' },
]

const userPageListMail = reactive([
  {
    label: '全部联系人',
    value: 'all',
    children: [{ label: '李献雷', value: '80346689' }],
  },
])

const auditorValues = ref([])
const recipientValues = ref([])

const handleAuditorChange = (userNos) => {
  const allOption = userPageListMail.find((option) => option.value === 'all')
  if (!allOption) return

  allOption.children ||= []
  userNos.forEach((userNo) => {
    const user = userPageList.find((item) => item.userNo === userNo)
    if (!user) return

    const exists = allOption.children.some(
      (item) => String(item.value) === String(userNo),
    )
    if (!exists) {
      allOption.children.push({
        label: user.userName,
        value: user.userNo,
      })
    }

    const hasRecipient = recipientValues.value.some(
      (path) => String(path.at(-1)) === String(userNo),
    )
    if (!hasRecipient) {
      recipientValues.value.push(['all', user.userNo])
    }
  })
}
</script>

<style scoped>
.audit-recipient-selector {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  box-sizing: border-box;
  width: min(900px, calc(100% - 32px));
  margin: 32px auto;
  padding: 24px;
  background: #fff;
  border-radius: 8px;
}

.audit-recipient-selector :deep(.el-form-item) {
  flex: 1 1 260px;
  min-width: 0;
}

.audit-recipient-selector :deep(.el-select),
.audit-recipient-selector :deep(.el-cascader) {
  width: 100%;
}
</style>
