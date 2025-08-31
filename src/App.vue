<template>
  <div>
    <!-- Navbar -->
    <nav class="navbar navbar-dark bg-dark px-4">
      <a class="navbar-brand text-white fw-bold" href="#">Vue Shop</a>
      <button class="btn btn-outline-light position-relative" @click="toggleCart">
        🛒 Cart
        <span class="badge bg-danger position-absolute top-0 start-100 translate-middle">
          {{ cartCount }}
        </span>
      </button>
    </nav>

    <div class="container my-4">
      <!-- Discount Message -->
      <div v-if="discount > 0" class="alert alert-success text-center">
        🎉 Special Offer: {{ discount }}% off your cart!
      </div>

      <!-- Products -->
      <div v-if="products.length > 0" class="row g-4">
        <div 
          class="col-md-4" 
          v-for="(product, index) in products" 
          :key="index"
        >
          <div class="card h-100 shadow-sm" :class="{ 'opacity-50': !product.inStock }">
            <img 
              class="card-img-top" 
              v-bind:src="product.image" 
              :alt="product.name"
            />
            <div class="card-body">
              <h5 class="card-title">{{ product.name }}</h5>
              <p class="card-text">{{ product.description }}</p>
              <p><strong>💵 ${{ product.price }}</strong></p>

              <!-- Stock status -->
              <p v-if="product.inStock" class="text-success">✅ In Stock</p>
              <p v-else class="text-danger">❌ Out of Stock</p>

              <button 
                class="btn btn-primary w-100"
                :disabled="!product.inStock"
                @click="addToCart(product)"
              >
                Add to Cart
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- لو مفيش منتجات -->
      <div v-else class="alert alert-warning text-center mt-4">
        No products available 😢
      </div>
    </div>

    <!-- Offcanvas Cart -->
    <div class="offcanvas offcanvas-end" tabindex="-1" id="cartSidebar" ref="cartSidebar">
      <div class="offcanvas-header">
        <h5 class="offcanvas-title">🛍 Your Cart</h5>
        <button type="button" class="btn-close" @click="toggleCart"></button>
      </div>
      <div class="offcanvas-body">
        <ul class="list-group mb-3">
          <li 
            v-for="(item, i) in cart" 
            :key="i" 
            class="list-group-item d-flex justify-content-between align-items-center"
          >
            {{ item.name }} (x{{ item.quantity || 1 }}) - ${{ (item.price * (item.quantity || 1)).toFixed(2) }}
            <button class="btn btn-sm btn-danger" @click="removeFromCart(i)">✖️</button>
          </li>
        </ul>
        <h5 v-if="cartCount > 0">Total: ${{ totalPrice }}</h5>
        <p v-else class="text-muted">Cart is empty</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      discount: 10,
      cart: [],
      products: [
        {
          name: "Wireless Headphones",
          price: 1000,
          inStock: true,
          description: "High quality wireless headphones.",
          image: "https://media.istockphoto.com/id/1412240771/photo/headphones-on-white-background.webp?a=1&b=1&s=612x612&w=0&k=20&c=pb7g-pshveovgjtWAMKHk-xYXOypavxTy7EVUfVOO_o="
        },
        {
          name: "Smart Watch",
          price: 25000,
          inStock: true,
          description: "Track your fitness and notifications.",
          image: "https://media.istockphoto.com/id/1286099942/photo/close-up-of-hand-touching-smartwatch-with-health-app-on-the-screen-gadget-for-fitness-active.webp?a=1&b=1&s=612x612&w=0&k=20&c=3hQz5H3ZEeL6HnntJIj8m1w6W9z4xDUlY7Z2dMQtlgM="
        },
        {
          name: "Gaming Mouse",
          price: 500,
          inStock: false,
description: "Ergonomic design with RGB lights.",
          image: "https://images.unsplash.com/photo-1613141412501-9012977f1969?w=600&auto=format&fit=crop&q=60&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8M3x8R2FtaW5nJTIwTW91c2V8ZW58MHx8MHx8fDA%3D"
        },
        {
          name: "Laptop",
          price: 50000,
          inStock: true,
          description: "Powerful laptop for work and gaming.",
          image: "https://images.unsplash.com/photo-1517336714731-489689fd1ca8?w=400&h=300&fit=crop"
        },
        {
          name: "Bluetooth Speaker",
          price: 5000,
          inStock: true,
          description: "Portable speaker with great sound.",
          image: "https://images.unsplash.com/photo-1589256469067-ea99122bbdc4?w=600&auto=format&fit=crop&q=60&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mnx8Qmx1ZXRvb3RoJTIwU3BlYWtlcnxlbnwwfHwwfHx8MA%3D%3D"
        },
        {
          name: "Camera",
          price: 20000,
          inStock: false,
          description: "Capture your best moments.",
          image: "https://images.unsplash.com/photo-1516035069371-29a1b244cc32?w=600&auto=format&fit=crop&q=60&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mnx8Y2FtZXJhfGVufDB8fDB8fHww"
        }
      ]
    };
  },
  computed: {
    cartCount() {
      return this.cart.reduce((sum, item) => sum + (item.quantity || 1), 0);
    },
    totalPrice() {
      let total = this.cart.reduce((sum, item) => sum + item.price * (item.quantity || 1), 0);
      return (total - total * (this.discount / 100)).toFixed(2);
    }
  },
  methods: {
    addToCart(product) {
      const existing = this.cart.find(item => item.name === product.name);
      if (existing) {
        existing.quantity += 1;
      } else {
        this.cart.push({ ...product, quantity: 1 });
      }
    },
    removeFromCart(index) {
      this.cart.splice(index, 1);
    },
    toggleCart() {
      const sidebar = this.$refs.cartSidebar;
      sidebar.classList.toggle("show");
    }
  }
};
</script>

<style>
body {
  background: #f8f9fa;
}
.card {
  transition: transform 0.2s;
}
.card:hover {
  transform: scale(1.05);
}
.offcanvas {
  visibility: hidden;
  background: #fff;
  width: 300px;
  transition: transform 0.3s ease-in-out, visibility 0.3s;
}
.offcanvas.show {
  visibility: visible;
  transform: translateX(0);
}
.offcanvas-end {
  transform: translateX(100%);
  right: 0;
  top: 0;
  height: 100%;
  position: fixed;
  z-index: 1050;
  box-shadow: -2px 0 10px rgba(0,0,0,0.2);
}
.card-img-top {
  height: 200px;       
  object-fit: cover;   
}

.card-body {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}
</style>