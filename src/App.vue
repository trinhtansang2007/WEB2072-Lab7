<script setup>
import Bai1 from "./Labs/Lab-6/Bai1.vue";
import Bai2 from "./Labs/Lab-6/Bai2.vue";
import Bai3 from "./Labs/Lab-6/Bai3.vue";
import Bai4 from "./Labs/Lab-6/Bai4.vue";
</script>

<template>
  <div class="container py-4">
    <h1 class="h3 mb-4">Lab 6 — Lifecycle Hooks và Axios</h1>

    <section class="mb-5">
      <h2 class="h5 text-secondary">Bài 1 — Trạng thái Online / Offline</h2>
      <Bai1 />
    </section>

    <hr />

    <section class="mb-5">
      <h2 class="h5 text-secondary">Bài 2 — Tải bài viết</h2>
      <Bai2 />
    </section>

    <hr />

    <section class="mb-5">
      <h2 class="h5 text-secondary">Bài 3 — Danh sách người dùng</h2>
      <Bai3 />
    </section>

    <hr />

    <section class="mb-5">
      <h2 class="h5 text-secondary">Bài 4 — Thêm người dùng</h2>
      <Bai4 />
    </section>
  </div>
</template>
