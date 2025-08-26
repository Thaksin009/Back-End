<template>
  <div :class="theme">
    <!-- Theme Toggle Button -->
    <div class="theme-toggle">
      <button @click="toggleTheme">
        Switch to {{ theme === 'light' ? 'Dark' : 'Light' }} Mode
      </button>
    </div>

    <div class="container">
      <h1>My Gallery</h1>
      <div class="card-grid">
        <div class="card" v-for="item in items" :key="item.id">
          <div class="image-container">
            <img :src="item.image" alt="Thumbnail" />
            <div class="overlay">
              <button class="overlay-button">Learn More</button>
            </div>
          </div>
          <div class="card-body">
            <h2>{{ item.title }}</h2>
            <p>{{ item.description }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const theme = ref('light');
const toggleTheme = () => {
  theme.value = theme.value === 'light' ? 'dark' : 'light';
  localStorage.setItem('theme', theme.value);
};

if (localStorage.getItem('theme')) {
  theme.value = localStorage.getItem('theme');
}

const items = [
  { id: 1, title: 'Beautiful Sunset', description: 'A stunning view of the sunset at the beach.', image: 'https://static.vecteezy.com/system/resources/previews/036/758/082/non_2x/ai-generated-beautiful-sunset-on-the-beach-sea-waves-and-splashes-photo.jpg' },
  { id: 2, title: 'Mountain Peak', description: 'Snowy mountains touching the sky.', image: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ27QWfoF1Zxd-FZYMVtWysCXOT0-r_Dl132g&s' },
  { id: 3, title: 'Forest Trail', description: 'Walkway through a dense forest.', image: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRiGPqbh2yiBUpcssXROqMTpnOd1JPd27QR7A&s' },
  { id: 4, title: 'City Night Lights', description: 'Skyline glowing at night.', image: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSlxALQbMenhLg0ilE0h62pADhMBneg6vaZpQ&s' },
  { id: 5, title: 'Ocean Waves', description: 'Waves crashing onto the shore.', image: 'https://images.newscientist.com/wp-content/uploads/2020/09/16181027/credit_mohamed-khaki-eyeem-getty-images_web.jpg?crop=16:9,smart&width=1200&height=675&upscale=true' },
  { id: 6, title: 'Desert Dunes', description: 'Golden sands and hot sun.', image: 'https://cdn.britannica.com/42/150942-050-242D5D33/Sand-dunes-Sahara-desert.jpg' },
];
</script>

<style scoped>
/* Common Styles */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
}

h1 {
  text-align: center;
  margin-bottom: 2rem;
  font-size: 2rem;
}

.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 24px;
}

.card {
  border-radius: 15px;
  overflow: hidden;
  transition: transform 0.3s ease, box-shadow 0.3s ease, background 0.3s ease;
}

.card:hover {
  transform: translateY(-8px);
}

.image-container {
  position: relative;
  overflow: hidden;
  border-bottom: 3px solid;
}

.card img {
  width: 100%;
  height: 180px;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.card:hover img {
  transform: scale(1.05);
}

/* Overlay */
.overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0,0,0,0); /* initial transparent */
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background-color 0.3s ease;
}

.image-container:hover .overlay {
  background-color: rgba(0,0,0,0.35);
}

.overlay-button {
  padding: 0.5rem 1rem;
  border-radius: 8px;
  border: none;
  font-weight: 600;
  cursor: pointer;
  background: #38bdf8;
  color: #ffffff;
  opacity: 0;
  transition: opacity 0.3s ease, transform 0.3s ease;
}

.image-container:hover .overlay-button {
  opacity: 1;
  transform: translateY(-2px);
}

.card-body {
  padding: 1rem;
}

.card-body h2 {
  font-size: 1.3rem;
  margin-bottom: 0.5rem;
}

.card-body p {
  font-size: 0.9rem;
}

/* Light Theme */
.light {
  background-color: #f0f9ff;
  color: #0c4a6e;
}

.light h1 {
  color: #0c4a6e;
}

.light .card {
  background: linear-gradient(135deg, #d0f0ff 0%, #a0e0ff 100%);
  box-shadow: 0 8px 20px rgba(0, 123, 255, 0.2);
}

.light .image-container {
  border-bottom-color: #7dd3fc;
}

.light .card-body h2 {
  color: #064e76;
}

.light .card-body p {
  color: #1e40af;
}

/* Dark Theme */
.dark {
  background-color: #0f172a;
  color: #f0f9ff;
}

.dark h1 {
  color: #7dd3fc;
}

.dark .card {
  background: linear-gradient(135deg, #1e3a8a 0%, #3b82f6 100%);
  box-shadow: 0 8px 20px rgba(0, 123, 255, 0.5);
}

.dark .image-container {
  border-bottom-color: #38bdf8;
}

.dark .card-body h2 {
  color: #ffffff;
}

.dark .card-body p {
  color: #dbeafe;
}

.overlay-button.dark {
  background: #0ea5e9;
}

/* Theme Toggle Button */
.theme-toggle {
  text-align: center;
  margin-bottom: 1.5rem;
}

.theme-toggle button {
  padding: 0.5rem 1rem;
  border-radius: 8px;
  border: none;
  font-weight: 600;
  cursor: pointer;
  background: #38bdf8;
  color: #ffffff;
  transition: background 0.3s ease;
}

.theme-toggle button:hover {
  background: #0ea5e9;
}
</style>
