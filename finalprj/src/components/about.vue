<template>
  <div style="min-height: 100vh; background: linear-gradient(to bottom, #f0f9ff, #e0f2fe); padding: 60px 20px;">
    <div style="max-width: 1000px; margin: 0 auto;">
      <h1 style="text-align: center; font-size: 48px; color: #2d3748; margin-bottom: 20px; font-weight: 700;">About Us</h1>
      <p style="text-align: center; font-size: 18px; color: #4a5568; margin-bottom: 60px;">Learn more about our bakery and our passion for baking</p>
      
      <div style="background: white; border-radius: 20px; padding: 60px; box-shadow: 0 10px 40px rgba(0,0,0,0.1); margin-bottom: 40px;">
        <div style="text-align: center; font-size: 80px; margin-bottom: 30px;">👨‍🍳</div>
        <h2 style="color: #667eea; font-size: 32px; margin-bottom: 25px; text-align: center;">Our Story</h2>
        <p style="color: #4a5568; font-size: 18px; line-height: 1.8; margin-bottom: 20px;">
          Founded in 2015, our bakery started with a simple dream: to bring joy to people's lives through delicious, handcrafted baked goods. What began as a small home kitchen operation has grown into a beloved local bakery known for quality and creativity.
        </p>
        <p style="color: #4a5568; font-size: 18px; line-height: 1.8; margin-bottom: 20px;">
          We believe in using only the finest ingredients, traditional baking techniques, and a whole lot of love in everything we create. Each cake, pastry, and cookie is made fresh daily by our skilled bakers who pour their hearts into their craft.
        </p>
        <p style="color: #4a5568; font-size: 18px; line-height: 1.8;">
          Our mission is to be more than just a bakery – we want to be part of your celebrations, your daily rituals, and your special moments. Thank you for letting us be a sweet part of your life!
        </p>
      </div>

      <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 30px;">
        <div style="background: white; padding: 40px; border-radius: 15px; box-shadow: 0 5px 20px rgba(0,0,0,0.08); text-align: center;">
          <div style="font-size: 50px; margin-bottom: 20px;">🏆</div>
          <h3 style="color: #667eea; font-size: 22px; margin-bottom: 15px;">Award Winning</h3>
          <p style="color: #718096; font-size: 16px; line-height: 1.6;">Recognized for excellence in baking and customer service</p>
        </div>
        
        <div style="background: white; padding: 40px; border-radius: 15px; box-shadow: 0 5px 20px rgba(0,0,0,0.08); text-align: center;">
          <div style="font-size: 50px; margin-bottom: 20px;">🌱</div>
          <h3 style="color: #667eea; font-size: 22px; margin-bottom: 15px;">Fresh Ingredients</h3>
          <p style="color: #718096; font-size: 16px; line-height: 1.6;">We source locally and use only premium quality ingredients</p>
        </div>
        
        <div style="background: white; padding: 40px; border-radius: 15px; box-shadow: 0 5px 20px rgba(0,0,0,0.08); text-align: center;">
          <div style="font-size: 50px; margin-bottom: 20px;">❤️</div>
          <h3 style="color: #667eea; font-size: 22px; margin-bottom: 15px;">Made with Love</h3>
          <p style="color: #718096; font-size: 16px; line-height: 1.6;">Every item is handcrafted with care and passion</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'About'
}
</script>