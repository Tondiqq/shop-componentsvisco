<template>
  <button :class="['category-button', categoryClass]">
    <span class="category-icon">{{ icon }}</span>
    <span class="category-name">{{ name }}</span>
  </button>
</template>

<script setup>
defineProps(['name', 'icon', 'categoryClass'])
</script>

<style scoped>
.category-button {
  display: flex; flex-direction: column; align-items: center; gap: 0.5rem;
  padding: 1.5rem 2rem; border: none; border-radius: 16px; font-size: 1rem;
  font-weight: 600; cursor: pointer; transition: all 0.3s ease;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1); min-width: 150px;
}
.category-button:hover { transform: translateY(-4px); box-shadow: 0 8px 12px rgba(0, 0, 0, 0.15); }
.category-icon { font-size: 2.5rem; }
.electronics { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; }
.clothing { background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%); color: white; }
.toys { background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%); color: white; }
.books { background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%); color: white; }
.sports { background: linear-gradient(135deg, #fa709a 0%, #fee140 100%); color: white; }
.home { background: linear-gradient(135deg, #30cfd0 0%, #330867 100%); color: white; }
</style>