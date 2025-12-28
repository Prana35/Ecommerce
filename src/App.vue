<template>
  <div id="app" :class="backgroundClass">
    
    <div class="bg-shape"></div>

    <div v-if="loading" class="card">
      <div class="loader-container">
        <div class="spinner"></div>
        <p>Loading content...</p>
      </div>
    </div>

    <div v-else-if="isUnavailable" class="card unavailable-card">
      <div class="unavailable-content">
        <div class="sad-face">☹</div>
        <div class="text-content">
          <p>This product is unavailable to show</p>
          <button class="btn btn-outline" @click="nextProduct">Next product</button>
        </div>
      </div>
    </div>

    <div v-else class="card product-card" :class="categoryClass">
      
      <div class="left-column">
        <img :src="currentProduct.image" :alt="currentProduct.title" class="product-img">
      </div>

      <div class="right-column">
        <div class="product-header">
          <h1 class="product-title">{{ currentProduct.title }}</h1>
          
          <div class="product-meta">
            <span class="product-category">{{ currentProduct.category }}</span>
            <div class="product-rating">
              <span>{{ currentProduct.rating && currentProduct.rating.rate }}/5</span>
              
              <div class="rating-circles">
                <span v-for="n in 5" :key="n" 
                      class="circle" 
                      :class="{ 'filled': n <= Math.round(currentProduct.rating && currentProduct.rating.rate) }">
                </span>
              </div>
            </div>
          </div>
        </div>

        <div class="product-description">
          <p>{{ currentProduct.description }}</p>
        </div>

        <div class="product-footer">
          <div class="product-price">${{ currentProduct.price }}</div>
          <div class="cta-buttons">
            <button class="btn btn-fill">Buy now</button>
            <button class="btn btn-outline" @click="nextProduct">Next product</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      index: 1,           // Mulai dari ID 1 (Pria)
      loading: false,     // Status loading
      currentProduct: {}, // Data produk
      isUnavailable: false // Status validasi kategori
    };
  },
  computed: {
    // Menentukan Class CSS Layout (style-men atau style-women)
    categoryClass() {
      if (this.currentProduct.category === "men's clothing") {
        return 'style-men';
      } else if (this.currentProduct.category === "women's clothing") {
        return 'style-women';
      }
      return 'style-unavailable';
    },
    // Menentukan Warna Background Body
    backgroundClass() {
      if (this.loading) return 'bg-loading';
      if (this.isUnavailable) return 'bg-unavailable';
      
      if (this.currentProduct.category === "men's clothing") {
        return 'bg-men';
      } else if (this.currentProduct.category === "women's clothing") {
        return 'bg-women';
      }
      return 'bg-unavailable';
    }
  },
  methods: {
    async fetchProduct() {
      this.loading = true;
      this.isUnavailable = false;

      try {
        // Fetch API
        const response = await fetch(`https://fakestoreapi.com/products/${this.index}`);
        const data = await response.json();

        // Validasi Kategori: Hanya terima Men/Women
        if (
          data.category === "men's clothing" || 
          data.category === "women's clothing"
        ) {
          this.currentProduct = data;
          this.isUnavailable = false;
        } else {
          // Kategori lain masuk unavailable
          this.currentProduct = data;
          this.isUnavailable = true;
        }

      } catch (error) {
        console.error("Error:", error);
        this.isUnavailable = true;
      } finally {
        this.loading = false;
      }
    },

    nextProduct() {
      // LOGIKA KHUSUS UNTUK DEMO/PORTFOLIO:
      // Agar user tidak perlu klik terlalu banyak untuk melihat tampilan wanita.
      
      if (this.index === 4) {
        // Jika sudah di akhir baju Pria (id: 4), lompat ke baju Wanita (id: 15)
        this.index = 15;
      } 
      else if (this.index === 20) {
        // Jika sudah di akhir baju Wanita (id: 20), tampilkan 1 contoh Unavailable (id: 5)
        this.index = 5;
      } 
      else if (this.index === 5) {
        // Setelah lihat Unavailable, balik ke awal (id: 1)
        this.index = 1;
      } 
      else {
        // Urutan normal (+1)
        this.index++;
      }
      
      this.fetchProduct();
    }
  },
  mounted() {
    this.fetchProduct();
  }
};
</script>

<style>
/* === IMPORT FONTS === */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');

/* === COLOR PALETTE VARIABLES (Sesuai Figma) === */
:root {
  /* Pria (Men) */
  --men-primary: #002772;
  --men-bg: #D6E6FF;
  
  /* Wanita (Women) */
  --women-primary: #720060;
  --women-bg: #FDE2FF;

  /* Netral / Unavailable */
  --bg-gray: #DCDCDC;
  --text-main: #1E1E1E;
  --text-sec: #3F3F3F;
  --white: #FFFFFF;
}

/* === GLOBAL RESET === */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: 'Inter', sans-serif;
}

body, html {
  width: 100%;
  height: 100%;
}

/* === MAIN LAYOUT === */
#app {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  width: 100%;
  position: relative;
  transition: background-color 0.5s ease;
}

/* Background Logic */
.bg-men { background-color: var(--men-bg); }
.bg-women { background-color: var(--women-bg); }
.bg-unavailable, .bg-loading { background-color: var(--bg-gray); }

/* Decoration Shape */
.bg-shape {
  position: absolute;
  top: -20%;
  width: 100%;
  height: 50%;
  background: rgba(255, 255, 255, 0.4);
  z-index: 0;
}

/* === CARD CONTAINER === */
.card {
  position: relative;
  z-index: 10;
  background-color: var(--white);
  width: 90%;
  max-width: 1034px;
  min-height: 580px;
  border-radius: 10px;
  box-shadow: 0px 4px 20px rgba(0, 0, 0, 0.2);
  display: flex;
  padding: 50px;
  overflow: hidden;
}

/* === LOADING COMPONENT === */
.loader-container {
  width: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  color: var(--text-sec);
  font-weight: 600;
}
.spinner {
  border: 8px solid #f3f3f3;
  border-top: 8px solid var(--text-sec);
  border-radius: 50%;
  width: 60px;
  height: 60px;
  animation: spin 1s linear infinite;
  margin-bottom: 20px;
}
@keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

/* === UNAVAILABLE COMPONENT === */
.unavailable-card {
  justify-content: center;
  align-items: center;
  background-image: url("data:image/svg+xml,%3Csvg width='100%25' height='100%25' xmlns='http://www.w3.org/2000/svg'%3E%3Cdefs%3E%3Cpattern id='p' width='100' height='100' patternUnits='userSpaceOnUse'%3E%3Cpath d='M0 100 V 50 Q 25 25 50 50 t 50 0 V 100 z' fill='%23e0e0e0' opacity='0.5'/%3E%3C/pattern%3E%3C/defs%3E%3Crect width='100%25' height='100%25' fill='url(%23p)'/%3E%3C/svg%3E");
  background-size: cover;
}
.unavailable-content {
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;
}
.sad-face {
  font-size: 100px;
  color: #ccc;
  margin-bottom: 20px;
}
.unavailable-content p {
  font-size: 20px;
  color: var(--text-main);
  margin-bottom: 20px;
}
.unavailable-content .btn-outline {
  border: 2px solid var(--text-main);
  color: var(--text-main);
  width: 60%;
}

/* === AVAILABLE PRODUCT LAYOUT === */
.product-card {
  gap: 50px;
}

/* Left Column (Image) */
.left-column {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
}
.product-img {
  max-width: 300px;
  max-height: 400px;
  width: auto;
  object-fit: contain;
}

/* Right Column (Details) */
.right-column {
  flex: 1.5;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.product-title {
  font-size: 28px;
  font-weight: 700;
  margin-bottom: 20px;
  line-height: 1.2;
}

.product-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 16px;
  color: var(--text-sec);
  border-bottom: 1px solid #ddd;
  padding-bottom: 10px;
  margin-bottom: 20px;
}

.product-rating {
  display: flex;
  align-items: center;
  gap: 5px;
}

/* Rating Bullets */
.rating-circles .circle {
  display: inline-block;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  margin-left: 2px;
  border: 1px solid transparent; 
}

.product-description p {
  font-size: 16px;
  color: var(--text-main);
  line-height: 1.6;
  text-align: justify;
  max-height: 180px;
  overflow-y: auto;
}

.product-footer {
  margin-top: auto;
  padding-top: 20px;
  border-top: 1px solid #ddd;
}

.product-price {
  font-size: 28px;
  font-weight: 700;
  margin-bottom: 15px;
}

.cta-buttons {
  display: flex;
  gap: 15px;
}

.btn {
  flex: 1;
  padding: 12px;
  font-size: 16px;
  font-weight: 700;
  cursor: pointer;
  border-radius: 4px;
  transition: all 0.2s ease;
  background: transparent;
}

/* === THEME: MEN (PRIA) === */
.style-men .product-title,
.style-men .product-price,
.style-men .product-category { color: var(--men-primary); }
.style-men .rating-circles .circle { border: 2px solid var(--men-primary); }
.style-men .rating-circles .circle.filled { background-color: var(--men-primary); }

.style-men .btn-fill {
  background-color: var(--men-primary);
  color: var(--white);
  border: 2px solid var(--men-primary);
}
.style-men .btn-outline {
  background-color: var(--white);
  color: var(--men-primary);
  border: 2px solid var(--men-primary);
}

/* === THEME: WOMEN (WANITA) === */
.style-women .product-title,
.style-women .product-price,
.style-women .product-category { color: var(--women-primary); }
.style-women .rating-circles .circle { border: 2px solid var(--women-primary); }
.style-women .rating-circles .circle.filled { background-color: var(--women-primary); }

.style-women .btn-fill {
  background-color: var(--women-primary);
  color: var(--white);
  border: 2px solid var(--women-primary);
}
.style-women .btn-outline {
  background-color: var(--white);
  color: var(--women-primary);
  border: 2px solid var(--women-primary);
}

/* === RESPONSIVE === */
@media (max-width: 768px) {
  .card {
    flex-direction: column;
    height: auto;
    padding: 30px;
    gap: 30px;
  }
  .left-column, .right-column { width: 100%; }
  .product-img { max-height: 250px; }
  .cta-buttons { flex-direction: column; }
}
</style>