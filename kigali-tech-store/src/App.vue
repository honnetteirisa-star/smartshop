<template>
  <div>

    <!-- NAVBAR -->
    <header class="navbar">
      <h1 class="logo">🛍️ SmartShop</h1>

      <nav>
        <a @click.prevent="currentPage='home'">Home</a>
        <a @click.prevent="currentPage='products'">Products</a>
        <a @click.prevent="currentPage='deals'">Deals</a>
        <a @click.prevent="currentPage='contact'">Contact</a>
      </nav>

      <input v-model="search" placeholder="Search..." />
    </header>

    <!-- HOME -->
    <section v-if="currentPage==='home'" class="hero">
      <h2>Shop Now</h2>
      <h3>Discover quality products at the best prices</h3>
      <p>Smart choices. Smarter shopping. Explore. Choose. Enjoy.</p>
    </section>

    <!-- PRODUCTS -->
    <section v-if="currentPage==='products'" class="products">
      <div v-for="product in filteredProducts" :key="product.id" class="card">
        
        <img :src="product.image" />

        <h4>{{ product.title }}</h4>

        <p class="price">${{ product.price }}</p>

        <!-- ⭐ RATINGS -->
        <p class="rating">
          ⭐ {{ product.rating.rate }} ({{ product.rating.count }} reviews)
        </p>

        <!-- BUY BUTTON -->
        <button class="buy" @click="addToCart(product)">Buy Now</button>
      </div>
    </section>

    <!-- DEALS -->
    <section v-if="currentPage==='deals'" class="page">
      <h2>🔥 Hot Deals</h2>
      <p>Special discounts coming soon...</p>
    </section>

    <!-- CONTACT -->
    <section v-if="currentPage==='contact'" class="page">
      <h2>📞 Contact Us</h2>
      <p>Email: smartshop@email.com</p>
      <p>Phone: +250 788 000 000</p>
    </section>

    <!-- CART -->
    <div v-if="cart.length > 0" class="cart">
      <h3>Total: ${{ totalPrice }}</h3>
      <button @click="showPayment = true">Proceed to Pay</button>
    </div>

    <!-- PAYMENT MODAL -->
    <div v-if="showPayment" class="modal">
      <div class="modal-content">
        <h2>Payment</h2>

        <input placeholder="Card Name" v-model="payment.name" />
        <input placeholder="Card Number" v-model="payment.number" />
        <input placeholder="Expiry Date" v-model="payment.expiry" />
        <input placeholder="CVV" v-model="payment.cvv" />

        <button @click="payNow">Pay Now</button>
        <button @click="showPayment=false">Cancel</button>
      </div>
    </div>

  </div>
</template>

<script>
export default {
  data() {
    return {
      search: "",
      currentPage: "home",
      products: [],
      cart: [],
      showPayment: false,

      payment: {
        name: "",
        number: "",
        expiry: "",
        cvv: ""
      }
    };
  },

  computed: {
    filteredProducts() {
      return this.products.filter(p =>
        p.title.toLowerCase().includes(this.search.toLowerCase())
      );
    },

    totalPrice() {
      return this.cart.reduce((sum, item) => sum + item.price, 0).toFixed(2);
    }
  },

  methods: {
    addToCart(product) {
      this.cart.push(product);
    },

    payNow() {
      if (!this.payment.name || !this.payment.number) {
        alert("Fill all fields");
        return;
      }

      alert("Payment Successful ✅");

      this.cart = [];
      this.showPayment = false;
    }
  },

  async mounted() {
    const res = await fetch("https://fakestoreapi.com/products");
    this.products = await res.json();
  }
};
</script>

<style>
body {
  margin: 0;
  font-family: Arial;
}

/* NAVBAR */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: #0f172a;
  color: white;
  padding: 15px 30px;
}

.navbar a {
  margin: 0 10px;
  cursor: pointer;
  color: white;
}

.logo {
  font-size: 20px;
}

/* HERO */
.hero {
  text-align: center;
  padding: 100px 20px;
  background: linear-gradient(to right, #3b82f6, #9333ea);
  color: white;
}

/* PRODUCTS */
.products {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
  padding: 30px;
}

.card {
  background: white;
  padding: 15px;
  border-radius: 10px;
  text-align: center;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.card img {
  height: 150px;
  object-fit: contain;
}

.price {
  font-weight: bold;
}

.rating {
  color: #f59e0b;
}

/* BUY BUTTON */
.buy {
  background: #22c55e;
  color: white;
  padding: 8px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

/* PAGES */
.page {
  text-align: center;
  padding: 50px;
}

/* CART */
.cart {
  text-align: center;
  padding: 20px;
}

/* MODAL */
.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.6);

  display: flex;
  justify-content: center;
  align-items: center;
}

.modal-content {
  background: white;
  padding: 20px;
  border-radius: 10px;
  width: 300px;
}

.modal-content input {
  width: 100%;
  margin: 5px 0;
  padding: 8px;
}
</style>