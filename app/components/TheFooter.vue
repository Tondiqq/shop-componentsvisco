<template>
  <footer class="footer">
    <div class="footer-section">
      <h3 class="footer-title">O nás</h3>
      <p class="footer-text">SuperShop je váš spolehlivý partner pro nákup elektroniky a dalších produktů.</p>
    </div>
    <div class="footer-section">
      <h3 class="footer-title">Kontakt</h3>
      <p class="footer-text">📧 info@supershop.cz | 📞 +420 123 456 789</p>
    </div>
    <div class="footer-section">
      <h3 class="footer-title">Sledujte nás</h3>
      <div class="social-buttons">
        <button class="social-button facebook">👤</button>
        <button class="social-button twitter">🐦</button>
        <button class="social-button instagram">📷</button>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer { background: linear-gradient(135deg, #2d3748 0%, #1a202c 100%); color: white; padding: 3rem 2rem; margin-top: 4rem; display: flex; justify-content: space-around; flex-wrap: wrap; gap: 2rem; }
.footer-title { font-size: 1.5rem; margin-bottom: 1rem; color: #e2e8f0; }
.footer-text { color: #cbd5e0; line-height: 1.6; }
.social-buttons { display: flex; gap: 1rem; }
.social-button { width: 50px; height: 50px; border: none; border-radius: 12px; font-size: 1.5rem; cursor: pointer; color: white; }
.facebook { background: #3b5998; }
.twitter { background: #1da1f2; }
.instagram { background: #e6683c; }
</style>