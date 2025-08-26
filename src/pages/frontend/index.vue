<template>
    <div class="container">
      <div class="header">
        <h1>My Gallery</h1>
        <p v-if="username">👋 Welcome, <strong>{{ username }}</strong>!</p>
      </div>
  
      <div class="card-grid">
        <div class="card" v-for="item in items" :key="item.id">
          <div class="image-wrapper">
            <img :src="item.image" :alt="item.title" />
          </div>
          <div class="card-body">
            <h2>{{ item.title }}</h2>
            <p>{{ item.description }}</p>
          </div>
        </div>
      </div>
    </div>
  </template>
  
  <script setup>
  import { ref } from 'vue';
  
  const username = ref(localStorage.getItem('username'));
  const items = [
    {
      id: 1,
      title: 'Beautiful Sunset',
      description: 'A stunning view of the sunset at the beach.',
      image: 'https://static.vecteezy.com/system/resources/previews/036/758/082/non_2x/ai-generated-beautiful-sunset-on-the-beach-sea-waves-and-splashes-photo.jpg',
    },
    {
      id: 2,
      title: 'Mountain Peak',
      description: 'Snowy mountains touching the sky.',
      image: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ27QWfoF1Zxd-FZYMVtWysCXOT0-r_Dl132g&s',
    },
    {
      id: 3,
      title: 'Forest Trail',
      description: 'Walkway through a dense forest.',
      image: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRiGPqbh2yiBUpcssXROqMTpnOd1JPd27QR7A&s',
    },
    {
      id: 4,
      title: 'City Night Lights',
      description: 'Skyline glowing at night.',
      image: 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSlxALQbMenhLg0ilE0h62pADhMBneg6vaZpQ&s',
    },
    {
      id: 5,
      title: 'Ocean Waves',
      description: 'Waves crashing onto the shore.',
      image: 'https://images.newscientist.com/wp-content/uploads/2020/09/16181027/credit_mohamed-khaki-eyeem-getty-images_web.jpg?crop=16:9,smart&width=1200&height=675&upscale=true',
    },
    {
      id: 6,
      title: 'Desert Dunes',
      description: 'Golden sands and hot sun.',
      image: 'https://cdn.britannica.com/42/150942-050-242D5D33/Sand-dunes-Sahara-desert.jpg',
    },
  ];
  </script>
  
  <style scoped>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600&display=swap');
  
  * {
    box-sizing: border-box;
  }
  
  body {
    font-family: 'Inter', sans-serif;
    margin: 0;
    background-color: #e3f2fd;
  }
  
  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 2rem;
  }
  
  .header {
    text-align: center;
    margin-bottom: 2.5rem;
    background-color: #bbdefb;
    padding: 1rem;
    border-radius: 10px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  }
  
  h1 {
    font-size: 2.5rem;
    color: #0d47a1;
    margin: 0;
  }
  
  .header p {
    font-size: 1.1rem;
    color: #2e7d32;
    margin-top: 0.5rem;
  }
  
  .card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 30px;
  }
  
  .card {
    background: #ffffff;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.07);
    transition: transform 0.3s ease, box-shadow 0.3s ease, border 0.3s ease;
    cursor: pointer;
    border: 2px solid transparent;
  }
  
  .card:hover {
    transform: translateY(-8px);
    box-shadow: 0 12px 24px rgba(0, 0, 0, 0.12);
    border: 2px solid #64b5f6;
  }
  
  .image-wrapper {
    width: 100%;
    height: 190px;
    overflow: hidden;
  }
  
  .image-wrapper img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.4s ease;
  }
  
  .card:hover .image-wrapper img {
    transform: scale(1.05);
  }
  
  .card-body {
    padding: 1rem;
    background-color: #fafafa;
  }
  
  .card-body h2 {
    font-size: 1.2rem;
    margin: 0 0 0.5rem;
    color: #1565c0;
  }
  
  .card-body p {
    font-size: 0.95rem;
    color: #555;
    line-height: 1.4;
  }
  </style>
  