<template>
  <article class="ticket-card" :class="{ 'ticket-card--featured': ticket.featured }">
    <div class="ticket-card__top">
      <div>
        <p v-if="ticket.featured" class="ticket-card__badge">Featured</p>
        <h3>{{ ticket.name }}</h3>
      </div>

      <button
        class="ticket-card__favourite"
        :class="{ 'ticket-card__favourite--active': isFavourite }"
        type="button"
        :aria-pressed="isFavourite"
        :aria-label="favouriteLabel"
        @click="$emit('toggle-favourite', ticket.id)"
      >
        <span aria-hidden="true">{{ isFavourite ? '♥' : '♡' }}</span>
      </button>
    </div>

    <p class="ticket-card__description">{{ ticket.description }}</p>

    <div class="ticket-card__price">
      <span>R</span>{{ ticket.price }}
    </div>

    <ul class="ticket-card__benefits">
      <li v-for="benefit in ticket.benefits" :key="benefit">
        {{ benefit }}
      </li>
    </ul>

    <slot name="actions">
      <button class="ticket-card__cta" type="button">
        Notify Me
      </button>
    </slot>
  </article>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  ticket: {
    type: Object,
    required: true
  },
  isFavourite: {
    type: Boolean,
    default: false
  }
})

defineEmits(['toggle-favourite'])

const favouriteLabel = computed(() =>
  props.isFavourite
    ? `Remove ${props.ticket.name} from favourites`
    : `Add ${props.ticket.name} to favourites`
)
</script>
