<template>
  <div id="app">
    <header class="app-header">
      <div class="container">
        <h1>Homes & Beyond</h1>
        <p>Discover your perfect stay in Cape Town</p>
        <div class="header-stats">
          <div class="stat">
            <span class="stat-number">{{ animatedTotalProperties }}</span>
            <span class="stat-label">Total Properties</span>
          </div>
          <div class="stat">
            <span class="stat-number">{{ animatedAvailableProperties }}</span>
            <span class="stat-label">Available Now</span>
          </div>
          <div class="stat">
            <span class="stat-number">{{ animatedBookmarkedProperties }}</span>
            <span class="stat-label">Bookmarked</span>
          </div>
        </div>
      </div>
    </header>
    <main>
      <router-view @stats-update="updateStats" />
    </main>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      animatedTotalProperties: 0,
      animatedAvailableProperties: 0,
      animatedBookmarkedProperties: 0,
      targetTotal: 0,
      targetAvailable: 0,
      targetBookmarked: 0
    }
  },
  methods: {
    updateStats(stats) {
      this.targetTotal = stats.total
      this.targetAvailable = stats.available
      this.targetBookmarked = stats.bookmarked
      this.animateNumbers()
    },
    animateNumbers() {
      this.animateValue('animatedTotalProperties', this.targetTotal, 1000)
      this.animateValue('animatedAvailableProperties', this.targetAvailable, 1000)
      this.animateValue('animatedBookmarkedProperties', this.targetBookmarked, 1000)
    },
    animateValue(prop, target, duration) {
      const start = this[prop]
      const increment = target > start ? 1 : -1
      const steps = Math.abs(target - start)
      const stepTime = Math.abs(Math.floor(duration / steps))
      
      if (steps === 0) return
      
      let current = start
      const timer = setInterval(() => {
        current += increment
        this[prop] = current
        if (current === target) {
          clearInterval(timer)
        }
      }, stepTime)
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #f8f9fa;
  color: #333;
}

#app {
  min-height: 100vh;
}

.app-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 2rem 0;
  text-align: center;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.app-header h1 {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
}

.app-header p {
  font-size: 1.1rem;
  opacity: 0.9;
  margin-bottom: 1.5rem;
}

.header-stats {
  display: flex;
  justify-content: center;
  gap: 3rem;
  flex-wrap: wrap;
}

.stat {
  text-align: center;
}

.stat-number {
  display: block;
  font-size: 2rem;
  font-weight: 700;
  margin-bottom: 0.25rem;
}

.stat-label {
  font-size: 0.9rem;
  opacity: 0.9;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

main {
  padding: 2rem 0;
}

@media (max-width: 768px) {
  .header-stats {
    gap: 1.5rem;
  }
  
  .stat-number {
    font-size: 1.5rem;
  }
}
</style>