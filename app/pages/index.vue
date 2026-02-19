<template>
  <div class="shop-page">
    <TheHeader />

    <div class="search-container">
      <div class="search-bar">
        <span class="search-icon">🔍</span>
        <input type="text" class="search-input" placeholder="Hledat produkty..." />
        <button class="search-button primary">Hledat</button>
      </div>
    </div>

    <div class="categories">
      <h2 class="section-title">Kategorie</h2>
      <div class="category-buttons">
        <CategoryCard v-for="c in cats" :key="c.name" v-bind="c" />
      </div>
    </div>

    <div class="products">
      <h2 class="section-title">Naše produkty</h2>
      <div class="product-grid">
        <ProductCard v-for="p in myProducts" :key="p.title" :product="p" />
      </div>
    </div>

    <TheFooter />
  </div>
</template>

<script setup>
const cats = [
  { name: 'Elektronika', icon: '💻', categoryClass: 'electronics' },
  { name: 'Oblečení', icon: '👕', categoryClass: 'clothing' },
  { name: 'Hračky', icon: '🧸', categoryClass: 'toys' },
  { name: 'Knihy', icon: '📚', categoryClass: 'books' }
];

const myProducts = [
  { title: 'Notebook Pro X1', description: 'Výkonný notebook pro práci i zábavu', price: 25990, rating: 5, image: 'https://picsum.photos/seed/laptop/300/300' },
  { title: 'Smartphone Ultra', description: 'Moderní telefon s perfektním fotoaparátem', price: 18990, rating: 4, image: 'https://picsum.photos/seed/phone/300/300' },
  { title: 'Sluchátka BassMax', description: 'Bezdrátová sluchátka s potlačením hluku', price: 3490, rating: 5, image: 'https://picsum.photos/seed/headphones/300/300' },
  { title: 'Chytré hodinky Fit', description: 'Sledujte své zdraví a fitness cíle', price: 5990, rating: 4, image: 'https://picsum.photos/seed/watch/300/300' }
];
</script>

<style>
/* Globální styly pro rozvržení stránky */
* { margin: 0; padding: 0; box-sizing: border-box; }
.shop-page { font-family: sans-serif; background: #f0f4f8; min-height: 100vh; }
.search-container { padding: 2rem; display: flex; justify-content: center; }
.search-bar { display: flex; background: white; padding: 0.75rem; border-radius: 16px; width: 100%; max-width: 600px; gap: 1rem; box-shadow: 0 4px 6px rgba(0,0,0,0.1); }
.search-input { flex: 1; border: none; outline: none; }
.search-button.primary { background: #667eea; color: white; border: none; border-radius: 12px; padding: 0.5rem 1rem; cursor: pointer; }
.section-title { font-size: 2rem; text-align: center; margin: 2rem 0; color: #2d3748; }
.category-buttons { display: flex; flex-wrap: wrap; gap: 1rem; justify-content: center; }
.products { padding: 2rem; max-width: 1400px; margin: 0 auto; }
.product-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 2rem; }
<!-- </style> -->