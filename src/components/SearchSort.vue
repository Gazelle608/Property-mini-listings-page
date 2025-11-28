<template>
  <div class="search-sort-container">
    <div class="controls">
      <div class="search-box">
        <input
          type="text"
          placeholder="Search by title, location, or type..."
          :value="searchQuery"
          @input="$emit('update:searchQuery', $event.target.value)"
          class="search-input"
        />
        <span class="search-icon">🔍</span>
      </div>
      
      <div class="price-range">
        <label for="price-range">Price Range: R{{ priceRange[0] }} - R{{ priceRange[1] }}</label>
        <div class="range-slider">
          <input
            type="range"
            id="price-range"
            :min="minPrice"
            :max="maxPrice"
            :value="priceRange[0]"
            @input="updateMinPrice($event)"
            class="range-input"
          />
          <input
            type="range"
            :min="minPrice"
            :max="maxPrice"
            :value="priceRange[1]"
            @input="updateMaxPrice($event)"
            class="range-input"
          />
        </div>
      </div>
      
      <div class="sort-controls">
        <label for="sort-select">Sort by price:</label>
        <select
          id="sort-select"
          :value="sortOrder"
          @change="$emit('update:sortOrder', $event.target.value)"
          class="sort-select"
        >
          <option value="low-to-high">Low to High</option>
          <option value="high-to-low">High to Low</option>
        </select>
      </div>
    </div>
    
    <div class="results-info">
      <p>{{ totalListings }} properties found</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SearchSort',
  props: {
    searchQuery: String,
    sortOrder: String,
    priceRange: Array,
    totalListings: Number
  },
  emits: ['update:searchQuery', 'update:sortOrder', 'update:priceRange'],
  data() {
    return {
      minPrice: 0,
      maxPrice: 5000
    }
  },
  methods: {
    updateMinPrice(event) {
      const min = parseInt(event.target.value)
      const max = Math.max(min, this.priceRange[1])
      this.$emit('update:priceRange', [min, max])
    },
    updateMaxPrice(event) {
      const max = parseInt(event.target.value)
      const min = Math.min(max, this.priceRange[0])
      this.$emit('update:priceRange', [min, max])
    }
  }
}
</script>

<style scoped>
.search-sort-container {
  background: white;
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.controls {
  display: flex;
  gap: 1.5rem;
  align-items: start;
  flex-wrap: wrap;
}

.search-box {
  position: relative;
  flex: 1;
  min-width: 300px;
}

.search-input {
  width: 100%;
  padding: 0.75rem 1rem 0.75rem 2.5rem;
  border: 2px solid #e1e5e9;
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.3s ease;
}

.search-input:focus {
  outline: none;
  border-color: #667eea;
}

.search-icon {
  position: absolute;
  left: 0.75rem;
  top: 50%;
  transform: translateY(-50%);
  color: #666;
}

.price-range {
  flex: 1;
  min-width: 250px;
}

.price-range label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: #555;
}

.range-slider {
  position: relative;
  height: 40px;
  display: flex;
  align-items: center;
}

.range-input {
  position: absolute;
  width: 100%;
  height: 4px;
  background: transparent;
  pointer-events: none;
  -webkit-appearance: none;
  appearance: none;
}

.range-input::-webkit-slider-thumb {
  pointer-events: all;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #667eea;
  cursor: pointer;
  -webkit-appearance: none;
}

.range-input::-moz-range-thumb {
  pointer-events: all;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #667eea;
  cursor: pointer;
  border: none;
}

.range-slider::before {
  content: '';
  position: absolute;
  height: 4px;
  width: 100%;
  background: #e1e5e9;
  border-radius: 2px;
}

.sort-controls {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  min-width: 200px;
}

.sort-controls label {
  font-weight: 500;
  color: #555;
}

.sort-select {
  padding: 0.75rem;
  border: 2px solid #e1e5e9;
  border-radius: 8px;
  font-size: 1rem;
  background: white;
  cursor: pointer;
  flex: 1;
}

.sort-select:focus {
  outline: none;
  border-color: #667eea;
}

.results-info {
  margin-top: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #e1e5e9;
}

.results-info p {
  color: #666;
  font-weight: 500;
}

@media (max-width: 768px) {
  .controls {
    flex-direction: column;
    align-items: stretch;
  }
  
  .search-box,
  .price-range {
    min-width: auto;
  }
}
</style>