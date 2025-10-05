<template>
  <div style="min-height: 100vh; background: linear-gradient(to bottom, #f8f9fa, #e9ecef); padding: 60px 20px;">
    <div style="max-width: 1200px; margin: 0 auto; text-align: center;">
      <h1 style="font-size: 48px; color: #2d3748; margin-bottom: 20px; font-weight: 700;">Welcome to Our Bakery</h1>
      <p style="font-size: 20px; color: #4a5568; margin-bottom: 40px; line-height: 1.6;">Freshly baked goods made with love every day</p>
      
      <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 30px; margin-top: 60px;">
        <div style="background: white; padding: 40px; border-radius: 15px; box-shadow: 0 4px 20px rgba(0,0,0,0.1); transition: transform 0.3s ease;" @mouseover="handleCardHover($event, true)" @mouseleave="handleCardHover($event, false)">
          <div style="font-size: 48px; margin-bottom: 20px;">🎂</div>
          <h3 style="color: #667eea; font-size: 24px; margin-bottom: 15px;">Custom Cakes</h3>
          <p style="color: #718096; font-size: 16px; line-height: 1.6;">Beautifully designed cakes for your special occasions</p>
        </div>
        
        <div style="background: white; padding: 40px; border-radius: 15px; box-shadow: 0 4px 20px rgba(0,0,0,0.1); transition: transform 0.3s ease;" @mouseover="handleCardHover($event, true)" @mouseleave="handleCardHover($event, false)">
          <div style="font-size: 48px; margin-bottom: 20px;">🥐</div>
          <h3 style="color: #667eea; font-size: 24px; margin-bottom: 15px;">Fresh Pastries</h3>
          <p style="color: #718096; font-size: 16px; line-height: 1.6;">Delicious pastries baked fresh every morning</p>
        </div>
        
        <div style="background: white; padding: 40px; border-radius: 15px; box-shadow: 0 4px 20px rgba(0,0,0,0.1); transition: transform 0.3s ease;" @mouseover="handleCardHover($event, true)" @mouseleave="handleCardHover($event, false)">
          <div style="font-size: 48px; margin-bottom: 20px;">🍪</div>
          <h3 style="color: #667eea; font-size: 24px; margin-bottom: 15px;">Cookies & More</h3>
          <p style="color: #718096; font-size: 16px; line-height: 1.6;">Homemade cookies and treats that melt in your mouth</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Home',
  methods: {
    handleCardHover(event, isHover) {
      if (isHover) {
        event.currentTarget.style.transform = 'translateY(-10px)';
      } else {
        event.currentTarget.style.transform = 'translateY(0)';
      }
    }
  }
}
</script>