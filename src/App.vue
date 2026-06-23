<template>
  <div class="landing-page">
    <header class="hero-section">
      <h1 class="title">{{ eventName }}</h1>
      <p class="subtitle">{{ eventDescription }}</p>
    </header>

    <main class="tickets-grid">
      <TicketCard 
        v-for="ticket in ticketTiers" 
        :key="ticket.id" 
        :ticket="ticket"
        @toggle-fav="handleToggleFav"
      />
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import TicketCard from './components/TicketCard.vue';

// Application state holding event data
const eventName = ref("Cape Town Food Fest");
const eventDescription = ref("An annual outdoor food festival that brings together chefs, street vendors, and musicians for a weekend of food, fun, and community.");

// Local data storage for the ticket tiers
const ticketTiers = ref([
  {
    id: 1,
    name: "Bronze Pass",
    price: 150,
    description: "Access to the main festival grounds and standard food stalls.",
    benefits: ["Entry to event", "Standard seating access", "Access to 50+ vendors"],
    isFeatured: false,
    isFavourite: false
  },
  {
    id: 2,
    name: "Silver Pass",
    price: 350,
    description: "Great value choice featuring included tasting tokens.",
    benefits: ["Entry to event", "3x Food tasting tokens", "Premium seating access", "Official festival lanyard"],
    isFeatured: true, // Styled differently to draw visual attention
    isFavourite: false
  },
  {
    id: 3,
    name: "Gold VIP Pass",
    price: 750,
    description: "The ultimate culinary experience with exclusive luxury lounge access.",
    benefits: ["VIP Express Entry", "Unlimited tasting tokens", "Exclusive masterclass access", "Complimentary drinks lounge"],
    isFeatured: false,
    isFavourite: false
  }
]);

// Interactive functionality to handle child component favorite toggle events
const handleToggleFav = (id) => {
  const selectedTicket = ticketTiers.value.find(ticket => ticket.id === id);
  if (selectedTicket) {
    selectedTicket.isFavourite = !selectedTicket.isFavourite;
  }
};
</script>

<style>
/* Global Reset and Layout */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
  background-color: #f8fafc;
  color: #1e293b;
  min-height: 100vh;
  padding: 4rem 1.5rem;
}

.landing-page {
  max-width: 1200px;
  margin: 0 auto;
}

/* Hero Section Styles */
.hero-section {
  text-align: center;
  margin-bottom: 4rem;
}

.hero-section .title {
  font-size: 3rem;
  font-weight: 800;
  color: #0f172a;
  margin-bottom: 1rem;
  letter-spacing: -0.5px;
}

.hero-section .subtitle {
  font-size: 1.15rem;
  color: #64748b;
  max-width: 650px;
  margin: 0 auto;
  line-height: 1.6;
}

/* Responsive Grid System (Fully adapts desktop to mobile) */
.tickets-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  align-items: stretch;
}

/* Mobile responsive scaling adjustment */
@media (max-width: 768px) {
  .hero-section .title {
    font-size: 2.25rem;
  }
  
  .tickets-grid {
    gap: 2.5rem; /* Extra breathing space when stacked vertically */
  }
}
</style>