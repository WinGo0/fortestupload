<template>
  <el-table ref="tableRef" :data="users" border>
    <el-table-column type="index" label="序号" width="70" />
    <el-table-column prop="name" label="姓名" />
    <el-table-column prop="age" label="年纪" />
    <el-table-column prop="gender" label="性别" />
    <el-table-column label="操作" width="100">
      <template #default="{ $index }">
        <el-button link type="danger" @click="users.splice($index, 1)">
          删除
        </el-button>
      </template>
    </el-table-column>
  </el-table>
</template>

<script setup>
import { nextTick, onBeforeUnmount, onMounted, ref } from 'vue'
import Sortable from 'sortablejs'

const users = ref([
  { name: '张三', age: 20, gender: '男' },
  { name: '李四', age: 22, gender: '女' },
  { name: '王五', age: 25, gender: '男' },
  { name: '赵六', age: 28, gender: '女' },
  { name: '孙七', age: 30, gender: '男' },
])

const tableRef = ref()
let sortable

onMounted(() => {
  const header = tableRef.value.$el.querySelector(
    '.el-table__header-wrapper thead tr',
  )
  sortable = Sortable.create(header, {
    animation: 150,
    onEnd: ({ oldIndex, newIndex }) => {
      if (oldIndex === newIndex) return
      const store = tableRef.value.store
      const columns = store.states._columns.value
      columns.splice(newIndex, 0, columns.splice(oldIndex, 1)[0])
      store.updateColumns()
      nextTick(() => tableRef.value.doLayout())
    },
  })
})

onBeforeUnmount(() => sortable?.destroy())
</script>
