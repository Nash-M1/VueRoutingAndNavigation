<template>
  <div style="min-height: 100vh; background: linear-gradient(to bottom, #fdf2f8, #fce7f3); padding: 60px 20px;">
    <div style="max-width: 1200px; margin: 0 auto;">
      <h1 style="text-align: center; font-size: 48px; color: #2d3748; margin-bottom: 20px; font-weight: 700;">Our Gallery</h1>
      <p style="text-align: center; font-size: 18px; color: #4a5568; margin-bottom: 60px;">Take a look at our delicious creations</p>
      
      <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(350px, 1fr)); gap: 40px;">
        <div style="background: white; border-radius: 20px; overflow: hidden; box-shadow: 0 10px 30px rgba(0,0,0,0.15); transition: transform 0.3s ease;" @mouseover="handleImageHover($event, true)" @mouseleave="handleImageHover($event, false)">
          <div style="height: 300px; width: 100%; overflow: hidden; background: linear-gradient(135deg, #8B4513, #D2691E); display: flex; align-items: center; justify-content: center; font-size: 80px;">
            🎂
          </div>
          <div style="padding: 30px;">
            <h3 style="color: #667eea; font-size: 24px; margin-bottom: 15px; font-weight: 600;">Chocolate Dream Cake</h3>
            <p style="color: #718096; font-size: 16px; line-height: 1.6; margin-bottom: 15px;">Rich, moist chocolate cake layered with smooth chocolate ganache and decorated with chocolate curls.</p>
            <div style="display: flex; justify-content: space-between; align-items: center;">
              <span style="color: #667eea; font-weight: 600; font-size: 18px;">$45.00</span>
              <span style="background: #667eea; color: white; padding: 8px 20px; border-radius: 20px; font-size: 14px; cursor: pointer;">Order Now</span>
            </div>
          </div>
        </div>

        <div style="background: white; border-radius: 20px; overflow: hidden; box-shadow: 0 10px 30px rgba(0,0,0,0.15); transition: transform 0.3s ease;" @mouseover="handleImageHover($event, true)" @mouseleave="handleImageHover($event, false)">
          <div style="height: 300px; width: 100%; overflow: hidden; background: linear-gradient(135deg, #FFB6C1, #FF69B4); display: flex; align-items: center; justify-content: center; font-size: 80px;">
            🍓
          </div>
          <div style="padding: 30px;">
            <h3 style="color: #667eea; font-size: 24px; margin-bottom: 15px; font-weight: 600;">Strawberry Delight</h3>
            <p style="color: #718096; font-size: 16px; line-height: 1.6; margin-bottom: 15px;">Light vanilla sponge cake with fresh strawberries and whipped cream frosting topped with strawberry slices.</p>
            <div style="display: flex; justify-content: space-between; align-items: center;">
              <span style="color: #667eea; font-weight: 600; font-size: 18px;">$42.00</span>
              <span style="background: #667eea; color: white; padding: 8px 20px; border-radius: 20px; font-size: 14px; cursor: pointer;">Order Now</span>
            </div>
          </div>
        </div>

        <div style="background: white; border-radius: 20px; overflow: hidden; box-shadow: 0 10px 30px rgba(0,0,0,0.15); transition: transform 0.3s ease;" @mouseover="handleImageHover($event, true)" @mouseleave="handleImageHover($event, false)">
          <div style="height: 300px; width: 100%; overflow: hidden; background: linear-gradient(135deg, #DC143C, #8B0000); display: flex; align-items: center; justify-content: center; font-size: 80px;">
            ❤️
          </div>
          <div style="padding: 30px;">
            <h3 style="color: #667eea; font-size: 24px; margin-bottom: 15px; font-weight: 600;">Red Velvet Classic</h3>
            <p style="color: #718096; font-size: 16px; line-height: 1.6; margin-bottom: 15px;">Classic red velvet cake with cream cheese frosting, perfectly moist and irresistibly delicious.</p>
            <div style="display: flex; justify-content: space-between; align-items: center;">
              <span style="color: #667eea; font-weight: 600; font-size: 18px;">$48.00</span>
              <span style="background: #667eea; color: white; padding: 8px 20px; border-radius: 20px; font-size: 14px; cursor: pointer;">Order Now</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Gallery',
  methods: {
    handleImageHover(event, isHover) {
      if (isHover) {
        event.currentTarget.style.transform = 'scale(1.05)';
      } else {
        event.currentTarget.style.transform = 'scale(1)';
      }
    }
  }
}
</script>