<template>
  <div class="property-card" :class="{ 'not-available': !property.available }">
    <div class="card-image">
      <img :src="property.image" :alt="property.title" />
      <div v-if="!property.available" class="availability-badge">
        Not Available
      </div>
      <button 
        class="bookmark-btn" 
        :class="{ bookmarked: isBookmarked }"
        @click="$emit('toggleBookmark', property.id)"
      >
        <BookmarkIcon :filled="isBookmarked" />
      </button>
    </div>
    
    <div class="card-content">
      <h3 class="property-title">{{ property.title }}</h3>
      <p class="property-location">📍 {{ property.location }}</p>
      
      <div class="property-details">
        <span class="property-type">{{ property.type }}</span>
        <span class="property-price">R{{ property.price.toLocaleString() }}/night</span>
      </div>
      
      <div class="property-features">
        <span>👤 {{ property.guests }}</span>
        <span>🛏️ {{ property.bedrooms }} bed</span>
        <span>🛁 {{ property.bathrooms }} bath</span>
      </div>
    </div>
  </div>
</template>

<script>
import BookmarkIcon from '@/components/icons/BookmarkIcon.vue'

export default {
  name: 'PropertyCard',
  components: {
    BookmarkIcon
  },
  props: {
    property: Object,
    isBookmarked: Boolean
  },
  emits: ['toggleBookmark']
}
</script>

<style scoped>
.property-card {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  transition: all 0.3s ease;
  position: relative;
}

.property-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 25px rgba(0,0,0,0.15);
}

.property-card.not-available {
  opacity: 0.7;
}

.card-image {
  position: relative;
  height: 200px;
  overflow: hidden;
}

.card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.property-card:hover .card-image img {
  transform: scale(1.05);
}

.availability-badge {
  position: absolute;
  top: 1rem;
  left: 1rem;
  background: #ff4757;
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% {
    box-shadow: 0 0 0 0 rgba(255, 71, 87, 0.7);
  }
  70% {
    box-shadow: 0 0 0 10px rgba(255, 71, 87, 0);
  }
  100% {
    box-shadow: 0 0 0 0 rgba(255, 71, 87, 0);
  }
}

.bookmark-btn {
  position: absolute;
  top: 1rem;
  right: 1rem;
  background: rgba(255, 255, 255, 0.9);
  border: none;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s ease;
}

.bookmark-btn:hover {
  background: white;
  transform: scale(1.1);
}

.bookmark-btn.bookmarked {
  background: #ff4757;
  animation: bounce 0.5s;
}

@keyframes bounce {
  0%, 20%, 60%, 100% {
    transform: translateY(0);
  }
  40% {
    transform: translateY(-10px);
  }
  80% {
    transform: translateY(-5px);
  }
}

.card-content {
  padding: 1.5rem;
}

.property-title {
  font-size: 1.2rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
  color: #333;
}

.property-location {
  color: #666;
  margin-bottom: 1rem;
  font-size: 0.9rem;
}

.property-details {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid #e1e5e9;
}

.property-type {
  background: #667eea;
  color: white;
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 500;
}

.property-price {
  font-size: 1.1rem;
  font-weight: 600;
  color: #2ed573;
}

.property-features {
  display: flex;
  gap: 1rem;
  font-size: 0.9rem;
  color: #666;
}

.property-features span {
  display: flex;
  align-items: center;
  gap: 0.25rem;
}
</style>