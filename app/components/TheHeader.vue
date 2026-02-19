<template>
  <header class="header">
    <div class="logo">
      <span class="logo-icon">🛒</span>
      <span class="logo-text">SuperShop</span>
    </div>
    <nav class="nav">
      <button class="nav-button primary"><span class="button-icon">🏠</span><span class="button-text">Domů</span></button>
      <button class="nav-button primary"><span class="button-icon">📦</span><span class="button-text">Produkty</span></button>
      <button class="nav-button primary"><span class="button-icon">ℹ️</span><span class="button-text">O nás</span></button>
      <button class="nav-button primary"><span class="button-icon">✉️</span><span class="button-text">Kontakt</span></button>
    </nav>
  </header>
</template>

<style scoped>
.header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 1.5rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}
.logo { display: flex; align-items: center; gap: 0.75rem; }
.logo-icon { font-size: 2rem; }
.logo-text { font-size: 1.75rem; font-weight: bold; color: white; }
.nav { display: flex; gap: 1rem; }
.nav-button {
  display: flex; align-items: center; gap: 0.5rem; padding: 0.75rem 1.5rem;
  border: none; border-radius: 12px; font-size: 1rem; font-weight: 600;
  cursor: pointer; transition: all 0.3s ease; box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}
.nav-button.primary { background: white; color: #667eea; }
.nav-button.primary:hover { transform: translateY(-2px); box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15); }
</style>