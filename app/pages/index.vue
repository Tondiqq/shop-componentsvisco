<template>
  <div class="shop-page">
    <!-- HEADER -->
    <header class="header">
      <div class="logo">
        <span class="logo-icon">🛒</span>
        <span class="logo-text">SuperShop</span>
      </div>
      <nav class="nav">
        <button class="nav-button primary">
          <span class="button-icon">🏠</span>
          <span class="button-text">Domů</span>
        </button>
        <button class="nav-button primary">
          <span class="button-icon">📦</span>
          <span class="button-text">Produkty</span>
        </button>
        <button class="nav-button primary">
          <span class="button-icon">ℹ️</span>
          <span class="button-text">O nás</span>
        </button>
        <button class="nav-button primary">
          <span class="button-icon">✉️</span>
          <span class="button-text">Kontakt</span>
        </button>
      </nav>
    </header>

    <!-- SEARCH BAR -->
    <div class="search-container">
      <div class="search-bar">
        <span class="search-icon">🔍</span>
        <input type="text" class="search-input" placeholder="Hledat produkty..." />
        <button class="search-button primary">
          <span class="button-text">Hledat</span>
        </button>
      </div>
    </div>

    <!-- CATEGORIES -->
    <div class="categories">
      <h2 class="section-title">Kategorie</h2>
      <div class="category-buttons">
        <button class="category-button electronics">
          <span class="category-icon">💻</span>
          <span class="category-name">Elektronika</span>
        </button>
        <button class="category-button clothing">
          <span class="category-icon">👕</span>
          <span class="category-name">Oblečení</span>
        </button>
        <button class="category-button toys">
          <span class="category-icon">🧸</span>
          <span class="category-name">Hračky</span>
        </button>
        <button class="category-button books">
          <span class="category-icon">📚</span>
          <span class="category-name">Knihy</span>
        </button>
        <button class="category-button sports">
          <span class="category-icon">⚽</span>
          <span class="category-name">Sport</span>
        </button>
        <button class="category-button home">
          <span class="category-icon">🏠</span>
          <span class="category-name">Domácnost</span>
        </button>
      </div>
    </div>

    <!-- PRODUCTS -->
    <div class="products">
      <h2 class="section-title">Naše produkty</h2>
      <div class="product-grid">

        <!-- PRODUCT 1 -->
        <div class="product-card">
          <div class="product-image">
            <img src="https://picsum.photos/seed/laptop/300/300" alt="Notebook" class="image" />
          </div>
          <div class="product-info">
            <h3 class="product-title">Notebook Pro X1</h3>
            <p class="product-description">Výkonný notebook pro práci i zábavu</p>
            <div class="product-rating">
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
            </div>
            <div class="product-footer">
              <span class="product-price">25 990 Kč</span>
              <button class="cart-button success">
                <span class="button-icon">🛒</span>
                <span class="button-text">Do košíku</span>
              </button>
            </div>
          </div>
        </div>

        <!-- PRODUCT 2 -->
        <div class="product-card">
          <div class="product-image">
            <img src="https://picsum.photos/seed/phone/300/300" alt="Telefon" class="image" />
          </div>
          <div class="product-info">
            <h3 class="product-title">Smartphone Ultra</h3>
            <p class="product-description">Moderní telefon s perfektním fotoaparátem</p>
            <div class="product-rating">
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star">⭐</span>
            </div>
            <div class="product-footer">
              <span class="product-price">18 990 Kč</span>
              <button class="cart-button success">
                <span class="button-icon">🛒</span>
                <span class="button-text">Do košíku</span>
              </button>
            </div>
          </div>
        </div>

        <!-- PRODUCT 3 -->
        <div class="product-card">
          <div class="product-image">
            <img src="https://picsum.photos/seed/headphones/300/300" alt="Sluchátka" class="image" />
          </div>
          <div class="product-info">
            <h3 class="product-title">Sluchátka BassMax</h3>
            <p class="product-description">Bezdrátová sluchátka s potlačením hluku</p>
            <div class="product-rating">
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
            </div>
            <div class="product-footer">
              <span class="product-price">3 490 Kč</span>
              <button class="cart-button success">
                <span class="button-icon">🛒</span>
                <span class="button-text">Do košíku</span>
              </button>
            </div>
          </div>
        </div>

        <!-- PRODUCT 4 -->
        <div class="product-card">
          <div class="product-image">
            <img src="https://picsum.photos/seed/watch/300/300" alt="Hodinky" class="image" />
          </div>
          <div class="product-info">
            <h3 class="product-title">Chytré hodinky Fit</h3>
            <p class="product-description">Sledujte své zdraví a fitness cíle</p>
            <div class="product-rating">
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star">⭐</span>
            </div>
            <div class="product-footer">
              <span class="product-price">5 990 Kč</span>
              <button class="cart-button success">
                <span class="button-icon">🛒</span>
                <span class="button-text">Do košíku</span>
              </button>
            </div>
          </div>
        </div>

        <!-- PRODUCT 5 -->
        <div class="product-card">
          <div class="product-image">
            <img src="https://picsum.photos/seed/camera/300/300" alt="Fotoaparát" class="image" />
          </div>
          <div class="product-info">
            <h3 class="product-title">Digitální fotoaparát Z5</h3>
            <p class="product-description">Profesionální kvalita pro každého</p>
            <div class="product-rating">
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
            </div>
            <div class="product-footer">
              <span class="product-price">32 990 Kč</span>
              <button class="cart-button success">
                <span class="button-icon">🛒</span>
                <span class="button-text">Do košíku</span>
              </button>
            </div>
          </div>
        </div>

        <!-- PRODUCT 6 -->
        <div class="product-card">
          <div class="product-image">
            <img src="https://picsum.photos/seed/tablet/300/300" alt="Tablet" class="image" />
          </div>
          <div class="product-info">
            <h3 class="product-title">Tablet Mega Screen</h3>
            <p class="product-description">Velká obrazovka pro multimédia</p>
            <div class="product-rating">
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star">⭐</span>
            </div>
            <div class="product-footer">
              <span class="product-price">12 490 Kč</span>
              <button class="cart-button success">
                <span class="button-icon">🛒</span>
                <span class="button-text">Do košíku</span>
              </button>
            </div>
          </div>
        </div>

        <!-- PRODUCT 7 -->
        <div class="product-card">
          <div class="product-image">
            <img src="https://picsum.photos/seed/keyboard/300/300" alt="Klávesnice" class="image" />
          </div>
          <div class="product-info">
            <h3 class="product-title">Herní klávesnice RGB</h3>
            <p class="product-description">Mechanická klávesnice s podsvícením</p>
            <div class="product-rating">
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star">⭐</span>
            </div>
            <div class="product-footer">
              <span class="product-price">2 890 Kč</span>
              <button class="cart-button success">
                <span class="button-icon">🛒</span>
                <span class="button-text">Do košíku</span>
              </button>
            </div>
          </div>
        </div>

        <!-- PRODUCT 8 -->
        <div class="product-card">
          <div class="product-image">
            <img src="https://picsum.photos/seed/mouse/300/300" alt="Myš" class="image" />
          </div>
          <div class="product-info">
            <h3 class="product-title">Bezdrátová myš Ergo</h3>
            <p class="product-description">Ergonomický design pro pohodlí</p>
            <div class="product-rating">
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
            </div>
            <div class="product-footer">
              <span class="product-price">890 Kč</span>
              <button class="cart-button success">
                <span class="button-icon">🛒</span>
                <span class="button-text">Do košíku</span>
              </button>
            </div>
          </div>
        </div>

        <!-- PRODUCT 9 -->
        <div class="product-card">
          <div class="product-image">
            <img src="https://picsum.photos/seed/monitor/300/300" alt="Monitor" class="image" />
          </div>
          <div class="product-info">
            <h3 class="product-title">Monitor UltraWide 34"</h3>
            <p class="product-description">Širokoúhlý monitor pro maximální produktivitu</p>
            <div class="product-rating">
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star">⭐</span>
            </div>
            <div class="product-footer">
              <span class="product-price">15 990 Kč</span>
              <button class="cart-button success">
                <span class="button-icon">🛒</span>
                <span class="button-text">Do košíku</span>
              </button>
            </div>
          </div>
        </div>

        <!-- PRODUCT 10 -->
        <div class="product-card">
          <div class="product-image">
            <img src="https://picsum.photos/seed/speaker/300/300" alt="Reproduktor" class="image" />
          </div>
          <div class="product-info">
            <h3 class="product-title">Bluetooth reproduktor Bass</h3>
            <p class="product-description">Přenosný reproduktor s výborným zvukem</p>
            <div class="product-rating">
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
              <span class="star filled">⭐</span>
            </div>
            <div class="product-footer">
              <span class="product-price">1 990 Kč</span>
              <button class="cart-button success">
                <span class="button-icon">🛒</span>
                <span class="button-text">Do košíku</span>
              </button>
            </div>
          </div>
        </div>

      </div>
    </div>

    <!-- FOOTER -->
    <footer class="footer">
      <div class="footer-section">
        <h3 class="footer-title">O nás</h3>
        <p class="footer-text">SuperShop je váš spolehlivý partner pro nákup elektroniky a dalších produktů.</p>
      </div>
      <div class="footer-section">
        <h3 class="footer-title">Kontakt</h3>
        <p class="footer-text">📧 info@supershop.cz</p>
        <p class="footer-text">📞 +420 123 456 789</p>
        <p class="footer-text">📍 Praha, Česká republika</p>
      </div>
      <div class="footer-section">
        <h3 class="footer-title">Sledujte nás</h3>
        <div class="social-buttons">
          <button class="social-button facebook">
            <span class="button-icon">👤</span>
          </button>
          <button class="social-button twitter">
            <span class="button-icon">🐦</span>
          </button>
          <button class="social-button instagram">
            <span class="button-icon">📷</span>
          </button>
          <button class="social-button youtube">
            <span class="button-icon">▶️</span>
          </button>
        </div>
      </div>
    </footer>
  </div>
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.shop-page {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  min-height: 100vh;
  background: linear-gradient(to bottom, #f0f4f8, #e2e8f0);
}

/* HEADER */
.header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 1.5rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.logo-icon {
  font-size: 2rem;
}

.logo-text {
  font-size: 1.75rem;
  font-weight: bold;
  color: white;
}

.nav {
  display: flex;
  gap: 1rem;
}

.nav-button {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 12px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.nav-button.primary {
  background: white;
  color: #667eea;
}

.nav-button.primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
}

/* SEARCH */
.search-container {
  padding: 2rem;
  display: flex;
  justify-content: center;
}

.search-bar {
  display: flex;
  align-items: center;
  background: white;
  padding: 0.75rem 1.25rem;
  border-radius: 16px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  width: 100%;
  max-width: 600px;
  gap: 1rem;
}

.search-icon {
  font-size: 1.5rem;
}

.search-input {
  flex: 1;
  border: none;
  outline: none;
  font-size: 1rem;
  padding: 0.5rem;
}

.search-button {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 12px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.search-button.primary {
  background: #667eea;
  color: white;
}

.search-button.primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
  background: #5568d3;
}

/* CATEGORIES */
.categories {
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

.section-title {
  font-size: 2rem;
  color: #2d3748;
  margin-bottom: 1.5rem;
  text-align: center;
}

.category-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  justify-content: center;
}

.category-button {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  padding: 1.5rem 2rem;
  border: none;
  border-radius: 16px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  min-width: 150px;
}

.category-button.electronics {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.category-button.clothing {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  color: white;
}

.category-button.toys {
  background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
  color: white;
}

.category-button.books {
  background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
  color: white;
}

.category-button.sports {
  background: linear-gradient(135deg, #fa709a 0%, #fee140 100%);
  color: white;
}

.category-button.home {
  background: linear-gradient(135deg, #30cfd0 0%, #330867 100%);
  color: white;
}

.category-button:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 12px rgba(0, 0, 0, 0.15);
}

.category-icon {
  font-size: 2.5rem;
}

.category-name {
  font-size: 1rem;
}

/* PRODUCTS */
.products {
  padding: 2rem;
  max-width: 1400px;
  margin: 0 auto;
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 2rem;
  margin-top: 2rem;
}

.product-card {
  background: white;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
}

.product-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 24px rgba(0, 0, 0, 0.15);
}

.product-image {
  width: 100%;
  height: 280px;
  overflow: hidden;
  background: #f7fafc;
}

.image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 16px 16px 0 0;
}

.product-info {
  padding: 1.5rem;
}

.product-title {
  font-size: 1.25rem;
  color: #2d3748;
  margin-bottom: 0.5rem;
  font-weight: 700;
}

.product-description {
  color: #718096;
  font-size: 0.95rem;
  margin-bottom: 1rem;
  line-height: 1.5;
}

.product-rating {
  display: flex;
  gap: 0.25rem;
  margin-bottom: 1rem;
}

.star {
  font-size: 1.25rem;
  opacity: 0.3;
}

.star.filled {
  opacity: 1;
}

.product-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #e2e8f0;
}

.product-price {
  font-size: 1.5rem;
  font-weight: bold;
  color: #667eea;
}

.cart-button {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1.25rem;
  border: none;
  border-radius: 12px;
  font-size: 0.95rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.cart-button.success {
  background: linear-gradient(135deg, #11998e 0%, #38ef7d 100%);
  color: white;
}

.cart-button.success:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
}

.button-icon {
  font-size: 1.1rem;
}

.button-text {
  font-size: inherit;
}

/* FOOTER */
.footer {
  background: linear-gradient(135deg, #2d3748 0%, #1a202c 100%);
  color: white;
  padding: 3rem 2rem;
  margin-top: 4rem;
  display: flex;
  justify-content: space-around;
  flex-wrap: wrap;
  gap: 2rem;
}

.footer-section {
  flex: 1;
  min-width: 250px;
}

.footer-title {
  font-size: 1.5rem;
  margin-bottom: 1rem;
  color: #e2e8f0;
}

.footer-text {
  color: #cbd5e0;
  margin-bottom: 0.75rem;
  line-height: 1.6;
}

.social-buttons {
  display: flex;
  gap: 1rem;
  margin-top: 1rem;
}

.social-button {
  width: 50px;
  height: 50px;
  border: none;
  border-radius: 12px;
  font-size: 1.5rem;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.social-button.facebook {
  background: linear-gradient(135deg, #3b5998 0%, #2d4373 100%);
}

.social-button.twitter {
  background: linear-gradient(135deg, #1da1f2 0%, #0c85d0 100%);
}

.social-button.instagram {
  background: linear-gradient(135deg, #f09433 0%, #e6683c 25%, #dc2743 50%, #cc2366 75%, #bc1888 100%);
}

.social-button.youtube {
  background: linear-gradient(135deg, #ff0000 0%, #cc0000 100%);
}

.social-button:hover {
  transform: translateY(-4px) scale(1.05);
  box-shadow: 0 6px 12px rgba(0, 0, 0, 0.3);
}
</style>
