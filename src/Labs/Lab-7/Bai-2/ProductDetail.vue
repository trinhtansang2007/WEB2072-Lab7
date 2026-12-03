<template>
  <div class="container">
    <h2>Chi tiết sản phẩm</h2>
    <div v-if="product">
      <h3>{{ product.name }}</h3>
      <p>Giá: {{ product.price }} VND</p>
      <p>Mô tả: {{ product.description }}</p>
      <p>Thể loại: {{ product.category }}</p>
      <p>Số lượng: {{ product.quantity }}</p>
      <img :src="product.imageUrl" alt="Hình ảnh sản phẩm" class="img-fluid" />
    </div>
    <div v-else-if="error">
      <p class="text-danger">{{ error }}</p>
    </div>
    <div v-else>
      <p>Đang tải dữ liệu sản phẩm...</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, watch } from "vue";
import { useRoute } from "vue-router";
import axios from "axios";

interface Product {
  name: string;
  price: number;
  description: string;
  category: string;
  quantity: number;
  imageUrl: string;
}

const product = ref<Product | null>(null);
const error = ref("");
const route = useRoute();

const fetchProduct = async () => {
  product.value = null;
  error.value = "";
  try {
    const response = await axios.get(`http://localhost:3000/products/${route.params.id}`);
    product.value = response.data;
  } catch {
    error.value = "Không tải được dữ liệu sản phẩm.";
  }
};

watch(() => route.params.id, fetchProduct, { immediate: true });
</script>
