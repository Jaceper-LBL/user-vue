<template>
  <div class="app-container">
    <!-- 登录页面 -->
    <div v-if="!isLogin" class="login-box">
      <el-card>
        <h2 style="text-align: center; margin-bottom: 20px;">系统登录</h2>
        <el-form :model="loginForm">
          <el-form-item>
            <el-input v-model="loginForm.username" placeholder="账号 " />
          </el-form-item>
          <el-form-item>
            <el-input v-model="loginForm.password" type="password" placeholder="密码 " />
          </el-form-item>
          <el-button type="primary" style="width: 100%;" @click="handleLogin">登 录</el-button>
        </el-form>
      </el-card>
    </div>

    <!-- 主系统页面 -->
    <el-card v-else class="box-card">
      <template #header>
        <div class="card-header">
          <h2>用户管理系统 (已登录)</h2>
          <div>
            <el-button type="primary" @click="openDialog('add')">新增用户</el-button>
            <el-button type="danger" @click="handleLogout">退出登录</el-button>
          </div>
        </div>
      </template>

      <el-table :data="tableData" border style="width: 100%">
        <el-table-column prop="id" label="ID" width="80" align="center" />
        <el-table-column prop="name" label="姓名" align="center" />
        <el-table-column prop="age" label="年龄" align="center" />
        <el-table-column label="操作" width="200" align="center">
          <template #default="scope">
            <el-button size="small" type="warning" @click="openDialog('edit', scope.row)">编辑</el-button>
            <el-button size="small" type="danger" @click="handleDelete(scope.row.id)">删除</el-button>
          </template>
        </el-table-column>
      </el-table>

      <div class="pagination-container">
        <el-pagination
            background
            layout="prev, pager, next, total"
            :total="total"
            :page-size="pageSize"
            :current-page="currentPage"
            @current-change="handlePageChange"
        />
      </div>
    </el-card>

    <!-- 弹窗 -->
    <el-dialog :title="dialogTitle" v-model="dialogVisible" width="30%">
      <el-form :model="formData" label-width="80px">
        <el-form-item label="姓名"><el-input v-model="formData.name" /></el-form-item>
        <el-form-item label="年龄"><el-input v-model.number="formData.age" type="number" /></el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="primary" @click="submitForm">确定</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import axios from 'axios'
import { ElMessage, ElMessageBox } from 'element-plus'

const API_BASE = 'http://localhost:8080/user'

// 登录状态
const isLogin = ref(false)
const loginForm = reactive({ username: '', password: '' })
let token = ''

onMounted(() => {
  const savedToken = localStorage.getItem('token')
  if (savedToken) {
    token = savedToken
    isLogin.value = true
    loadData()
  }
})

const handleLogin = () => {
  axios.post(`${API_BASE}/login`, loginForm).then(res => {
    if (res.data.code === 200) {
      token = res.data.data
      localStorage.setItem('token', token)
      isLogin.value = true
      ElMessage.success('登录成功')
      loadData()
    } else {
      ElMessage.error(res.data.msg)
    }
  })
}

const handleLogout = () => {
  localStorage.removeItem('token')
  isLogin.value = false
  token = ''
}

// 业务数据
const tableData = ref([])
const total = ref(0)
const currentPage = ref(1)
const pageSize = ref(5)
const dialogVisible = ref(false)
const dialogTitle = ref('新增用户')
const formData = reactive({ id: null, name: '', age: null })

const loadData = () => {
  axios.get(`${API_BASE}/page?page=${currentPage.value}&size=${pageSize.value}`, {
    headers: { Authorization: token }
  }).then(res => {
    if (res.data.code === 200) {
      tableData.value = res.data.data.records
      total.value = res.data.data.total
    }
  }).catch(err => {
    if (err.response && err.response.status === 401) {
      ElMessage.error('登录已过期')
      handleLogout()
    }
  })
}

const handlePageChange = (page) => { currentPage.value = page; loadData() }
const openDialog = (type, row = null) => {
  dialogVisible.value = true
  if (type === 'add') {
    dialogTitle.value = '新增用户'
    Object.assign(formData, { id: null, name: '', age: null })
  } else {
    dialogTitle.value = '修改用户'
    Object.assign(formData, row)
  }
}
const submitForm = () => {
  if (!formData.name || !formData.age) return ElMessage.warning('不能为空')
  const isAdd = formData.id === null
  const url = isAdd ? `${API_BASE}/add` : `${API_BASE}/update`
  const method = isAdd ? 'post' : 'put'
  axios({ method, url, data: formData, headers: { Authorization: token } }).then(res => {
    if (res.data.code === 200) {
      ElMessage.success('操作成功')
      dialogVisible.value = false
      loadData()
    }
  })
}
const handleDelete = (id) => {
  ElMessageBox.confirm('确定删除?', '提示', { type: 'warning' }).then(() => {
    axios.delete(`${API_BASE}/delete/${id}`, { headers: { Authorization: token } }).then(res => {
      if (res.data.code === 200) { ElMessage.success('删除成功'); loadData() }
    })
  }).catch(() => {})
}
</script>

<style scoped>
.app-container { padding: 30px; background-color: #f0f2f5; min-height: 100vh; }
.login-box { max-width: 400px; margin: 100px auto; }
.box-card { max-width: 900px; margin: 0 auto; }
.card-header { display: flex; justify-content: space-between; align-items: center; }
.pagination-container { margin-top: 20px; display: flex; justify-content: center; }
</style>