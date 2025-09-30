<script setup>
import { onMounted, ref } from "vue";
import Edit from "./components/Edit.vue";
import axios from "axios";
// import { get } from "node:http";

// 列表渲染
const list = ref([]);
const getList = async () => {
  const res = await axios.get("/list");
  list.value = res.data;
};

// 组件挂载时获取列表数据
onMounted(() => getList());

// 删除功能
const onDelete = async (id) => {
  console.log(id);
  await axios.delete(`/del/${id}`);
  getList();
};

// 编辑功能.打开弹框
const editRef = ref(null);
const onEdit = (row) => {
  editRef.value.open(row);
};
//2.回调数据()
</script>

<template>
  <div class="app">
    <el-table :data="list">
      <el-table-column label="ID" prop="id"></el-table-column>
      <el-table-column label="姓名" prop="name" width="150"></el-table-column>
      <el-table-column label="籍贯" prop="place"></el-table-column>
      <el-table-column label="操作" width="150">
        <template #default="{ row }">
          <el-button type="primary" link @click="onEdit(row)">编辑</el-button>
          <el-button type="danger" @click="onDelete(row.id)" link
            >删除</el-button
          >
        </template>
      </el-table-column>
    </el-table>
  </div>
  <Edit ref="editRef" @on-update="getList" />
</template>

<style scoped>
.app {
  width: 980px;
  margin: 100px auto 0;
}
</style>
