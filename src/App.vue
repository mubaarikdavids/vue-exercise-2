<template>
  <main :class="['app-shell', { 'app-shell--dark': isDarkMode }]">
    <section class="hero">
      <nav class="nav" aria-label="Main navigation">
        <a class="nav__brand" href="#top">Cape Town Food Fest</a>
        <button class="theme-toggle" type="button" @click="isDarkMode = !isDarkMode">
          {{ isDarkMode ? 'Light Mode' : 'Dark Mode' }}
        </button>
      </nav>

      <div class="hero__content" id="top">
        <p class="eyebrow">Weekend food, music and community</p>
        <h1>Cape Town Food Fest</h1>
        <p>
          Explore chef tastings, street food favourites and live music with a ticket tier
          that matches your weekend plans.
        </p>

        <div class="hero__stats" aria-label="Event highlights">
          <span>3 ticket tiers</span>
          <span>25+ vendors</span>
          <span>2 live stages</span>
        </div>
      </div>
    </section>

    <section class="tickets-section" aria-labelledby="tickets-heading">
      <div class="section-heading">
        <p class="eyebrow">Choose your pass</p>
        <h2 id="tickets-heading">Ticket options</h2>
        <p>
          Favourite the tier you like most, compare the benefits, and get ready for
          ticket sales to open.
        </p>
      </div>

      <div class="ticket-toolbar" aria-label="Ticket controls">
        <label for="sortOrder">Sort by price</label>
        <select id="sortOrder" v-model="sortOrder">
          <option value="featured">Featured first</option>
          <option value="low">Lowest first</option>
          <option value="high">Highest first</option>
        </select>
      </div>

      <div class="ticket-grid">
        <TicketCard
          v-for="ticket in sortedTickets"
          :key="ticket.id"
          :ticket="ticket"
          :is-favourite="favouriteIds.includes(ticket.id)"
          @toggle-favourite="toggleFavourite"
        />
      </div>

      <aside class="favourite-summary" aria-live="polite">
        {{ favouriteSummary }}
      </aside>
    </section>
  </main>
</template>

<script setup>
import { computed, ref } from 'vue'
import TicketCard from './components/TicketCard.vue'
import { ticketTiers } from './data/tickets'

const favouriteIds = ref([])
const sortOrder = ref('featured')
const isDarkMode = ref(false)

const sortedTickets = computed(() => {
  const tickets = [...ticketTiers]

  if (sortOrder.value === 'low') {
    return tickets.sort((a, b) => a.price - b.price)
  }

  if (sortOrder.value === 'high') {
    return tickets.sort((a, b) => b.price - a.price)
  }

  return tickets.sort((a, b) => Number(b.featured) - Number(a.featured))
})

const favouriteSummary = computed(() => {
  const count = favouriteIds.value.length

  if (count === 0) {
    return 'No favourite ticket selected yet.'
  }

  if (count === 1) {
    const selectedTicket = ticketTiers.find((ticket) => favouriteIds.value.includes(ticket.id))
    return `${selectedTicket.name} is saved as your favourite ticket.`
  }

  return `${count} ticket tiers are saved as favourites.`
})

function toggleFavourite(ticketId) {
  if (favouriteIds.value.includes(ticketId)) {
    favouriteIds.value = favouriteIds.value.filter((id) => id !== ticketId)
    return
  }

  favouriteIds.value = [...favouriteIds.value, ticketId]
}
</script>
