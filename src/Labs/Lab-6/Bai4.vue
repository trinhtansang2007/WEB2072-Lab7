<template>
  <div class="user-dashboard">
    <h1 class="h4">Thêm người dùng</h1>
    <form @submit.prevent="addUser">
      <div class="form-group mb-3">
        <label for="name">Tên:</label>
        <input id="name" type="text" v-model="newUser.name" class="form-control" required />
      </div>
      <div class="form-group mb-3">
        <label for="email">Email:</label>
        <input id="email" type="email" v-model="newUser.email" class="form-control" required />
      </div>
      <div class="form-group mb-3">
        <label for="password">Mật khẩu:</label>
        <input
          id="password"
          type="password"
          v-model="newUser.password"
          class="form-control"
          required
        />
      </div>
      <button type="submit" class="btn btn-primary" :disabled="saving">Thêm người dùng</button>
      <div v-if="message" class="alert mt-3" :class="messageClass">{{ message }}</div>
    </form>

    <h2 class="h5 mt-4">Danh sách người dùng</h2>
    <ul>
      <li v-for="user in users" :key="user.id">{{ user.name }} - {{ user.email }}</li>
    </ul>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import axios from "axios";

const users = ref([]);
const newUser = ref({ name: "", email: "", password: "" });
const saving = ref(false);
const message = ref("");
const messageClass = ref("alert-success");

const fetchUsers = async () => {
  try {
    const response = await axios.get("http://localhost:3000/users");
    users.value = response.data;
  } catch (error) {
    console.error("Có lỗi khi lấy danh sách người dùng:", error);
  }
};

const addUser = async () => {
  saving.value = true;
  message.value = "";
  try {
    const response = await axios.post("http://localhost:3000/signup", newUser.value);
    users.value.push(response.data);
    newUser.value = { name: "", email: "", password: "" };
    message.value = "Đã thêm người dùng.";
    messageClass.value = "alert-success";
  } catch (error) {
    console.error("Có lỗi khi thêm người dùng:", error);
    message.value = "Không thêm được người dùng. Hãy chạy API trước (npm run api).";
    messageClass.value = "alert-danger";
  } finally {
    saving.value = false;
  }
};

onMounted(() => {
  fetchUsers();
});
</script>
