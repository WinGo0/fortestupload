<template>
  <el-table ref="tableRef" :data="users" border>
    <el-table-column type="index" label="序号" width="70" fixed="left" />
    <el-table-column prop="name" label="姓名" />
    <el-table-column prop="age" label="年纪" />
    <el-table-column prop="gender" label="性别" />
    <el-table-column prop="department" label="部门" />
    <el-table-column prop="phone" label="手机号" width="130" />
    <el-table-column prop="email" label="邮箱" min-width="200" />
    <el-table-column prop="address" label="地址" min-width="220" />
    <el-table-column prop="employeeNo" label="工号" width="100" />
    <el-table-column prop="position" label="职位" width="120" />
    <el-table-column prop="education" label="学历" width="80" />
    <el-table-column prop="hireDate" label="入职日期" width="110" />
    <el-table-column prop="office" label="办公地点" width="100" />
    <el-table-column prop="status" label="员工状态" width="100" />
    <el-table-column prop="manager" label="直属上级" width="100" />
    <el-table-column prop="remark" label="备注" min-width="180" />
    <el-table-column label="操作" width="100" fixed="right">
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
  {
    name: '张三',
    age: 20,
    gender: '男',
    department: '研发部',
    phone: '13800001001',
    email: 'zhangsan@example.com',
    address: '上海市浦东新区世纪大道100号',
    employeeNo: 'EMP1001',
    position: '前端工程师',
    education: '本科',
    hireDate: '2022-03-15',
    office: '上海',
    status: '在职',
    manager: '王经理',
    remark: '核心项目成员',
  },
  {
    name: '李四',
    age: 22,
    gender: '女',
    department: '产品部',
    phone: '13800001002',
    email: 'lisi@example.com',
    address: '北京市朝阳区建国路88号',
    employeeNo: 'EMP1002',
    position: '产品经理',
    education: '硕士',
    hireDate: '2021-08-09',
    office: '北京',
    status: '在职',
    manager: '李总监',
    remark: '负责企业端产品',
  },
  {
    name: '王五',
    age: 25,
    gender: '男',
    department: '技术部',
    phone: '13800001003',
    email: 'wangwu@example.com',
    address: '深圳市南山区科技园路20号',
    employeeNo: 'EMP1003',
    position: '后端工程师',
    education: '本科',
    hireDate: '2023-01-05',
    office: '深圳',
    status: '在职',
    manager: '周经理',
    remark: '负责数据服务',
  },
  {
    name: '赵六',
    age: 28,
    gender: '女',
    department: '设计部',
    phone: '13800001004',
    email: 'zhaoliu@example.com',
    address: '杭州市西湖区文三路66号',
    employeeNo: 'EMP1004',
    position: 'UI设计师',
    education: '本科',
    hireDate: '2022-11-21',
    office: '杭州',
    status: '休假',
    manager: '陈主管',
    remark: '负责视觉规范',
  },
  {
    name: '孙七',
    age: 30,
    gender: '男',
    department: '市场部',
    phone: '13800001005',
    email: 'sunqi@example.com',
    address: '成都市高新区天府大道168号',
    employeeNo: 'EMP1005',
    position: '市场专员',
    education: '大专',
    hireDate: '2024-04-18',
    office: '成都',
    status: '试用',
    manager: '刘经理',
    remark: '负责西南区域',
  },
])

const tableRef = ref()
let sortable

onMounted(() => {
  const header = tableRef.value.$el.querySelector(
    '.el-table__header-wrapper thead tr',
  )
  sortable = Sortable.create(header, {
    animation: 150,
    filter: '.el-table-fixed-column--left, .el-table-fixed-column--right',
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
