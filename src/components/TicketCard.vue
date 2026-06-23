<template>
  <!-- Dynamic class binding applies 'featured-card' if isFeatured is true -->
  <div class="ticket-card" :class="{ 'featured-card': ticket.isFeatured }">
    <span v-if="ticket.isFeatured" class="featured-badge">Most Popular</span>

    <div class="card-header">
      <h3>{{ ticket.name }}</h3>
      <!-- Interactive favorite toggle button -->
      <button @click="$emit('toggle-fav', ticket.id)" class="fav-btn">
        {{ ticket.isFavourite ? "❤️" : "🤍" }}
      </button>
    </div>

    <div class="price-container">
      <span class="currency">R</span>
      <span class="price-amount">{{ ticket.price }}</span>
    </div>

    <p class="description">{{ ticket.description }}</p>

    <hr class="divider" />

    <ul class="benefits-list">
      <li v-for="(benefit, index) in ticket.benefits" :key="index">
        ✨ {{ benefit }}
      </li>
    </ul>

    <!-- Stretch goal: Call to action button -->
    <button class="cta-btn">Select Tier</button>
  </div>
</template>

<script setup>
// Expecting a single ticket object as a prop from App.vue
defineProps({
  ticket: {
    type: Object,
    required: true,
  },
});

// Defining the custom event name to notify the parent
defineEmits(["toggle-fav"]);
</script>

<style scoped>
.ticket-card {
  background: #ffffff;
  border: 2px solid #e2e8f0;
  border-radius: 16px;
  padding: 2rem;
  position: relative;
  display: flex;
  flex-direction: column;
  transition:
    transform 0.3s ease,
    box-shadow 0.3s ease;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
}

/* Hover effects */
.ticket-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 12px 20px -5px rgba(0, 0, 0, 0.1);
}

/* Featured tier styling to stand out visually */
.featured-card {
  border-color: #ff6b6b;
  box-shadow: 0 10px 25px rgba(255, 107, 107, 0.15);
}

.featured-badge {
  position: absolute;
  top: -14px;
  right: 24px;
  background: #ff6b6b;
  color: white;
  padding: 4px 14px;
  border-radius: 20px;
  font-size: 0.75rem;
  font-weight: bold;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.card-header h3 {
  margin: 0;
  font-size: 1.4rem;
  color: #1a202c;
}

.fav-btn {
  background: none;
  border: none;
  font-size: 1.4rem;
  cursor: pointer;
  padding: 4px;
  transition: transform 0.2s ease;
}

.fav-btn:hover {
  transform: scale(1.25);
}

.price-container {
  margin: 1.5rem 0 0.5rem 0;
  color: #1a202c;
}

.currency {
  font-size: 1.5rem;
  font-weight: 700;
  vertical-align: super;
  margin-right: 2px;
}

.price-amount {
  font-size: 2.8rem;
  font-weight: 800;
}

.description {
  color: #718096;
  font-size: 0.95rem;
  line-height: 1.5;
  margin: 0 0 1.5rem 0;
  min-height: 45px; /* Keeps cards aligned even if descriptions vary in length */
}

.divider {
  border: 0;
  border-top: 1px solid #edf2f7;
  margin-bottom: 1.5rem;
}

.benefits-list {
  list-style: none;
  padding: 0;
  margin: 0 0 2rem 0;
  text-align: left;
}

.benefits-list li {
  margin-bottom: 0.75rem;
  color: #4a5568;
  font-size: 0.95rem;
}

.cta-btn {
  margin-top: auto; /* Pushes button to bottom of the card */
  background: #2d3748;
  color: white;
  border: none;
  padding: 12px;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
}

.cta-btn:hover {
  background: #1a202c;
}

/* Make featured button match its theme */
.featured-card .cta-btn {
  background: #ff6b6b;
}

.featured-card .cta-btn:hover {
  background: #fa5252;
}
</style>
