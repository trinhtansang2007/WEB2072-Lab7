<template>
  <div>
    <button class="btn btn-primary" @click="fetchData">Tải bài viết</button>
    <div v-if="loading" class="mt-3">Đang tải dữ liệu...</div>
    <ul class="mt-3">
      <li v-for="post in posts" :key="post.id" class="mb-3">
        <h3 class="h5">{{ post.title }}</h3>
        <p>{{ post.body }}</p>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, onBeforeUpdate, onUpdated } from "vue";
import axios from "axios";

const posts = ref([]);
const loading = ref(false);

const fetchData = async () => {
  loading.value = true;
  try {
    const response = await axios.get("http://localhost:3000/posts");
    posts.value = response.data;
  } catch (error) {
    console.error("Có lỗi khi tải bài viết:", error);
  } finally {
    loading.value = false;
  }
};

onBeforeUpdate(() => {
  console.log("Component sẽ cập nhật.");
});

onUpdated(() => {
  console.log("Component đã cập nhật.");
});
</script>
