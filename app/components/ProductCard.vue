<template>
  <div class="product-card">
    <div class="product-image">
      <img :src="product.image" :alt="product.title" class="image" />
    </div>
    <div class="product-info">
      <h3 class="product-title">{{ product.title }}</h3>
      <p class="product-description">{{ product.description }}</p>
      <div class="product-rating">
        <span v-for="i in 5" :key="i" :class="['star', { filled: i <= product.rating }]">⭐</span>
      </div>
      <div class="product-footer">
        <span class="product-price">{{ product.price.toLocaleString() }} Kč</span>
        <button class="cart-button success">
          <span class="button-icon">🛒</span>
          <span class="button-text">Do košíku</span>
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps(['product'])
</script>

<style scoped>
.product-card { background: white; border-radius: 16px; overflow: hidden; box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1); transition: all 0.3s ease; }
.product-card:hover { transform: translateY(-8px); box-shadow: 0 12px 24px rgba(0, 0, 0, 0.15); }
.product-image { width: 100%; height: 280px; overflow: hidden; background: #f7fafc; }
.image { width: 100%; height: 100%; object-fit: cover; }
.product-info { padding: 1.5rem; }
.product-title { font-size: 1.25rem; color: #2d3748; margin-bottom: 0.5rem; font-weight: 700; }
.product-description { color: #718096; font-size: 0.95rem; margin-bottom: 1rem; line-height: 1.5; }
.product-rating { display: flex; gap: 0.25rem; margin-bottom: 1rem; }
.star { font-size: 1.25rem; opacity: 0.3; }
.star.filled { opacity: 1; }
.product-footer { display: flex; justify-content: space-between; align-items: center; margin-top: 1rem; padding-top: 1rem; border-top: 1px solid #e2e8f0; }
.product-price { font-size: 1.5rem; font-weight: bold; color: #667eea; }
.cart-button.success { background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%); color: white; border: none; border-radius: 12px; padding: 0.75rem 1.25rem; cursor: pointer; display: flex; align-items: center; gap: 0.5rem; }
</style>