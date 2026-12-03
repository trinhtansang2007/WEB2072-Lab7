<!-- Dashboard.vue -->
<template>
  <div class="container">
    <h2>Trang Dashboard</h2>
    <p>Chào mừng đến với trang Dashboard!</p>
    <p v-if="user">Xin chào {{ user.username || user.email }}.</p>
    <button type="button" class="btn btn-outline-danger" @click="logout">Đăng xuất</button>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";
import { useRouter } from "vue-router";

interface AuthUser {
  username?: string;
  email?: string;
}

const router = useRouter();
const rawUser = localStorage.getItem("user");
const user = ref<AuthUser | null>(rawUser ? JSON.parse(rawUser) : null);

if (!user.value) {
  // Nếu không có thông tin người dùng, chuyển hướng về trang đăng nhập
  window.location.href = "/login";
}

const logout = () => {
  localStorage.removeItem("token");
  localStorage.removeItem("user");
  router.push("/login");
};
</script>
