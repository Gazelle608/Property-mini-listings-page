<template>
  <div class="home">
    <div class="container">
      <SearchSort 
        :search-query="searchQuery"
        :sort-order="sortOrder"
        :price-range="priceRange"
        :total-listings="filteredProperties.length"
        @update:searchQuery="updateSearchQuery"
        @update:sortOrder="updateSortOrder"
        @update:priceRange="updatePriceRange"
      />
      
      <transition-group name="properties-grid" tag="div" class="properties-grid">
        <PropertyCard
          v-for="property in sortedProperties"
          :key="property.id"
          :property="property"
          :is-bookmarked="isBookmarked(property.id)"
          @toggle-bookmark="toggleBookmark"
        />
      </transition-group>
      
      <div v-if="filteredProperties.length === 0" class="no-results">
        <h3>No properties found</h3>
        <p>Try adjusting your search criteria</p>
      </div>
    </div>
  </div>
</template>

<script>
import SearchSort from '@/components/SearchSort.vue'
import PropertyCard from '@/components/PropertyCard.vue'
import propertyData from '@/data/properties.json'

export default {
  name: 'HomeView',
  components: {
    SearchSort,
    PropertyCard
  },
  data() {
    return {
      properties: propertyData,
      searchQuery: '',
      sortOrder: 'low-to-high',
      priceRange: [0, 5000],
      bookmarks: JSON.parse(localStorage.getItem('propertyBookmarks')) || []
    }
  },
  computed: {
    filteredProperties() {
      let filtered = this.properties
      
      if (this.searchQuery) {
        const query = this.searchQuery.toLowerCase()
        filtered = filtered.filter(property => 
          property.title.toLowerCase().includes(query) ||
          property.location.toLowerCase().includes(query) ||
          property.type.toLowerCase().includes(query)
        )
      }
      
      filtered = filtered.filter(property => 
        property.price >= this.priceRange[0] && 
        property.price <= this.priceRange[1]
      )
      
      return filtered
    },
    sortedProperties() {
      const properties = [...this.filteredProperties]
      return this.sortOrder === 'low-to-high' 
        ? properties.sort((a, b) => a.price - b.price)
        : properties.sort((a, b) => b.price - a.price)
    },
    availableProperties() {
      return this.properties.filter(property => property.available).length
    }
  },
  methods: {
    updateSearchQuery(query) {
      this.searchQuery = query
    },
    updateSortOrder(order) {
      this.sortOrder = order
    },
    updatePriceRange(range) {
      this.priceRange = range
    },
    isBookmarked(propertyId) {
      return this.bookmarks.includes(propertyId)
    },
    toggleBookmark(propertyId) {
      const index = this.bookmarks.indexOf(propertyId)
      if (index > -1) {
        this.bookmarks.splice(index, 1)
      } else {
        this.bookmarks.push(propertyId)
      }
      localStorage.setItem('propertyBookmarks', JSON.stringify(this.bookmarks))
      this.emitStats()
    },
    emitStats() {
      this.$emit('stats-update', {
        total: this.properties.length,
        available: this.availableProperties,
        bookmarked: this.bookmarks.length
      })
    }
  },
  mounted() {
    this.emitStats()
  },
  watch: {
    filteredProperties() {
      this.emitStats()
    }
  }
}
</script>

<style scoped>
.home {
  padding: 2rem 0;
}

.properties-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 2rem;
  margin-top: 2rem;
}

.properties-grid-move {
  transition: transform 0.5s ease;
}

.properties-grid-enter-active,
.properties-grid-leave-active {
  transition: all 0.5s ease;
}

.properties-grid-enter-from {
  opacity: 0;
  transform: scale(0.8);
}

.properties-grid-leave-to {
  opacity: 0;
  transform: scale(0.8);
}

.properties-grid-leave-active {
  position: absolute;
}

.no-results {
  text-align: center;
  padding: 3rem;
  color: #666;
}

.no-results h3 {
  margin-bottom: 1rem;
  font-size: 1.5rem;
}
</style>