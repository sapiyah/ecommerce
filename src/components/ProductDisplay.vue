<template>
  <!-- Kondisi loading -->
  <div class="container skeleton-loader" v-if="loading">
    <div class="men-section women-section unavailable-section">
      <!-- Bagian atas untuk background-->
      <div class="skeleton-top-bg-section">
        <!-- Card untuk product -->
        <div class="main-card">
          <!-- Bagian image product -->
          <div class="product-picture">
            <div class="skeleton-product-preview"></div>
          </div>
          <!-- Bagian detail product -->
          <div class="product-details">
            <h2 class="skeleton-product-title"></h2>
            <!-- Bagian rating product-->
            <div class="category-rating">
              <p class="skeleton-category"></p>
              <div class="rating">
                <p class="skeleton-rating-number"></p>
                <!-- Bagian rating circle -->
                <div class="skeleton-circles"></div>
              </div>
            </div>
            <!-- Bagian deskripsi produk -->
            <p class="skeleton-product-description">
              <span></span>
              <span></span>
              <span></span>
            </p>
            <p class="skeleton-price"></p>
            <!-- Bagian button -->
            <div class="action-button">
              <button class="skeleton-btn"></button>
              <button class="skeleton-btn"></button>
            </div>
          </div>
        </div>
      </div>
      <!-- Bagian bawah untuk background-->
      <div class="skeleton-bottom-bg-section"></div>
    </div>
  </div>

  <div class="container" v-else>
    <!-- Menampilkan men section untuk untuk kategori men -->
    <div class="men-section" v-if="product.category === MEN_CATEGORY">
      <!-- Bagian atas untuk background-->
      <section class="top-bg-section">
        <!-- Card untuk product -->
        <div class="main-card">
          <!-- Bagian image product -->
          <div class="product-picture">
            <img :src="product.image" :alt="product.title" class="product-preview" />
          </div>
          <!-- Bagian detail product -->
          <div class="product-details">
            <h2 class="product-title">
              {{ product.title }}
            </h2>
            <!-- Bagian rating product-->
            <div class="category-rating">
              <p class="category">
                {{ product.category }}
              </p>
              <div class="rating">
                <p class="rating-number">{{ product.rating.rate }}/5</p>
                <!-- Bagian rating circle -->
                <div class="circles">
                  <span
                    v-for="n in 5"
                    :key="n"
                    :class="['circle', { filled: n <= Math.round(product.rating?.rate) }]"
                  ></span>
                </div>
              </div>
            </div>
            <!-- Bagian deskripsi produk -->
            <p class="product-description">
              {{ product.description }}
            </p>
            <p class="price">${{ product.price }}</p>
            <!-- Bagian button -->
            <div class="action-button">
              <button class="btn-buy-now">Buy Now</button>
              <button class="btn-next-product" @click="nextProduct">Next Product</button>
            </div>
          </div>
        </div>
      </section>

      <!-- Bagian bawah untuk background-->
      <section class="bottom-bg-section"></section>
    </div>

    <!-- Menampilkan women section untuk untuk kategori women -->
    <div class="women-section" v-else-if="product.category === WOMEN_CATEGORY">
      <!-- Bagian atas untuk background-->
      <section class="top-bg-section">
        <!-- Card untuk product -->
        <div class="main-card">
          <!-- Bagian image product -->
          <div class="product-picture">
            <img :src="product.image" :alt="product.title" class="product-preview" />
          </div>
          <!-- Bagian detail product -->
          <div class="product-details">
            <h2 class="product-title">
              {{ product.title }}
            </h2>
            <!-- Bagian rating product-->
            <div class="category-rating">
              <p class="category">
                {{ product.category }}
              </p>
              <div class="rating">
                <p class="rating-number">{{ product.rating.rate }}/5</p>
                <!-- Bagian rating circle -->
                <div class="circles">
                  <span
                    v-for="n in 5"
                    :key="n"
                    :class="['circle', { filled: n <= Math.round(product.rating?.rate) }]"
                  ></span>
                </div>
              </div>
            </div>
            <!-- Bagian deskripsi produk -->
            <p class="product-description">
              {{ product.description }}
            </p>
            <p class="price">${{ product.price }}</p>
            <!-- Bagian button -->
            <div class="action-button">
              <button class="btn-buy-now">Buy Now</button>
              <button class="btn-next-product" @click="nextProduct">Next Product</button>
            </div>
          </div>
        </div>
      </section>

      <!-- Bagian bawah untuk background-->
      <section class="bottom-bg-section"></section>
    </div>

    <!-- Menampilkan unavailable section untuk untuk kategori yang tidak ada -->
    <div class="unavailable-section" v-else>
      <!-- Bagian atas untuk background -->
      <section class="top-bg-section">
        <!-- Card untuk display -->
        <div class="main-card">
          <div class="unavailable-details">
            <p class="unavailable-message">This product is unavailable to show</p>
            <button class="btn-next-product" @click="nextProduct">Next Product</button>
          </div>
        </div>
      </section>

      <!-- Bagian bawah untuk background -->
      <section class="bottom-bg-section"></section>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const product = ref({})
const index = ref(1)
const WOMEN_CATEGORY = "women's clothing"
const MEN_CATEGORY = "men's clothing"

const loading = ref(true)

// Fungsi untuk ambil data API
async function fetchProduct() {
  const response = await fetch(`https://fakestoreapi.com/products/${index.value}`)
  const data = await response.json()
  product.value = data
  loading.value = false
}

// Panggil pertama kali
onMounted(fetchProduct)

// Fungsi tombol "Next Product"
function nextProduct() {
  if (index.value < 20) {
    index.value++
  } else {
    index.value = 1 // kembali ke awal
  }
  fetchProduct()
}
</script>

<style></style>
