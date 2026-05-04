<template>
  <div class="products">
    <h1>🛍 Products</h1>

    <div v-if="loading">Loading products...</div>

    <div class="grid">
      <div v-for="product in products" :key="product.id" class="card">
        
        <img :src="product.image" alt="" />

        <h3>{{ product.title }}</h3>

        <p class="price">$ {{ product.price }}</p>

        <p class="rating">
          ⭐ {{ product.rating.rate }} ({{ product.rating.count }})
        </p>

        <button @click="buy(product)">
          Buy Now
        </button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "Products",
  data() {
    return {
      products: [],
      loading: true,
    };
  },

  async mounted() {
    try {
      const res = await fetch("https://fakestoreapi.com/products");
      this.products = await res.json();
    } catch (err) {
      console.log(err);
    } finally {
      this.loading = false;
    }
  },

  methods: {
    buy(product) {
      alert(`Payment initiated for: ${product.title}`);
    },
  },
};
</script>

<style scoped>
.products {
  padding: 20px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
}

.card {
  border: 1px solid #ddd;
  padding: 15px;
  border-radius: 10px;
  text-align: center;
  background: white;
}

img {
  width: 100px;
  height: 120px;
  object-fit: contain;
}

.price {
  font-weight: bold;
  color: green;
}

.app {
  font-family: Arial, sans-serif;
}

/* HEADER */
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 30px;
  background: white;
  border-bottom: 1px solid #eee;
}

.logo {
  font-size: 22px;
  font-weight: bold;
  color: #4b2aad;
}

.nav a {
  margin: 0 10px;
  text-decoration: none;
  color: #333;
  font-weight: 500;
}

.search-box {
  display: flex;
  gap: 5px;
}

.search-box input {
  padding: 7px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

.search-box button {
  background: #4b2aad;
  color: white;
  border: none;
  padding: 7px 12px;
  border-radius: 5px;
  cursor: pointer;
}

/* HERO */
.hero {
  text-align: center;
  padding: 50px 20px;
  background: linear-gradient(135deg, #f6f3ff, #ffffff);
}

.hero h1 {
  font-size: 40px;
  color: #4b2aad;
  margin-bottom: 10px;
}

.hero h3 {
  font-weight: 500;
  color: #333;
}

.hero p {
  margin-top: 10px;
  color: #666;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

button {
  margin-top: 10px;
  padding: 8px;
  background: black;
  color: white;
  border: none;
  cursor: pointer;
}
</style>