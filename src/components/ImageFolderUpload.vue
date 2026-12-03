<template>
  <div class="image-folder-upload">
    <h1>图片上传</h1>
    <a-radio-group v-model:value="uploadMode" class="mode-switch">
      <a-radio-button value="folder">选择文件夹</a-radio-button>
      <a-radio-button value="image">选择图片</a-radio-button>
    </a-radio-group>
    <AntUpload.Dragger
      :directory="uploadMode === 'folder'"
      multiple
      accept="image/*"
      :action="action"
      :before-upload="beforeUpload"
      :custom-request="uploadFile"
      :show-upload-list="true"
    >
      <Upload class="upload-icon" />
      <p class="ant-upload-text">
        {{ uploadMode === 'folder' ? '拖入文件夹，或点击选择' : '拖入图片，或点击选择' }}
      </p>
      <p class="ant-upload-hint">
        {{ uploadMode === 'folder' ? '按目录结构逐张上传' : '支持单张或多张图片' }}
      </p>
    </AntUpload.Dragger>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { Upload as AntUpload } from 'ant-design-vue'
import { ElMessage } from 'element-plus'
import { Upload } from '@element-plus/icons-vue'
import request from '@/utils/request'

const props = defineProps({
  action: { type: String, default: '/file/upload' },
  maxSize: { type: Number, default: 20 },
})

const uploadMode = ref('folder')
let queue = Promise.resolve()

const normalizePath = (path) =>
  String(path || '').replace(/\\/g, '/').replace(/^\/+/, '')

const relativePath = (file) => normalizePath(file.webkitRelativePath || file.name)

const directoryPath = (file) => relativePath(file).split('/').slice(0, -1).join('/')

const beforeUpload = (file) => {
  if (!file.type.startsWith('image/')) {
    ElMessage.error(`${file.name} 不是图片`)
    return false
  }
  if (file.size > props.maxSize * 1024 * 1024) {
    ElMessage.error(`${file.name} 超过 ${props.maxSize} MB`)
    return false
  }
  return true
}

const uploadFile = (options) => {
  const job = queue.then(async () => {
    const formData = new FormData()
    const path = directoryPath(options.file)

    formData.append('file', options.file)
    formData.append('path', path)
    formData.append('relativePath', relativePath(options.file))

    try {
      const response = await request.post(props.action, formData, {
        headers: { 'Content-Type': 'multipart/form-data' },
        onUploadProgress: ({ loaded, total }) => {
          if (total) options.onProgress({ percent: (loaded / total) * 100 })
        },
      })
      options.onSuccess(response)
    } catch (error) {
      options.onError(error)
    }
  })

  queue = job.catch(() => {})
  return { abort() {} }
}
</script>

<style scoped>
.image-folder-upload {
  height: 100%;
  padding: 32px;
  box-sizing: border-box;
  color: #25302d;
  background: #fff;
}

.image-folder-upload h1 {
  margin: 0 0 24px;
  font-size: 26px;
}

.mode-switch {
  display: block;
  margin-bottom: 16px;
}

.upload-icon {
  width: 36px;
  height: 36px;
  margin-bottom: 10px;
  color: #1677ff;
}

.image-folder-upload :deep(.ant-upload-drag) {
  max-width: 720px;
  height: auto;
  padding: 44px 20px;
  border-color: #c9d5d1;
  background: #fbfdfc;
}

.image-folder-upload :deep(.ant-upload-list) {
  max-width: 720px;
  margin-top: 18px;
}
</style>
