<template>
  <div style="min-height: 100vh; background: linear-gradient(to bottom, #fef3c7, #fde68a); padding: 60px 20px;">
    <div style="max-width: 800px; margin: 0 auto;">
      <h1 style="text-align: center; font-size: 48px; color: #2d3748; margin-bottom: 20px; font-weight: 700;">Contact Us</h1>
      <p style="text-align: center; font-size: 18px; color: #4a5568; margin-bottom: 60px;">We'd love to hear from you! Reach out for orders or inquiries</p>
      
      <div style="background: white; border-radius: 20px; padding: 50px; box-shadow: 0 10px 40px rgba(0,0,0,0.1); margin-bottom: 40px;">
        <form @submit.prevent="handleSubmit">
          <div style="margin-bottom: 25px;">
            <label style="display: block; color: #4a5568; font-weight: 600; margin-bottom: 10px; font-size: 16px;">Your Name</label>
            <input v-model="form.name" type="text" required style="width: 100%; padding: 15px; border: 2px solid #e2e8f0; border-radius: 10px; font-size: 16px; transition: border-color 0.3s ease;" @focus="handleFocus($event)" @blur="handleBlur($event)">
          </div>
          
          <div style="margin-bottom: 25px;">
            <label style="display: block; color: #4a5568; font-weight: 600; margin-bottom: 10px; font-size: 16px;">Email Address</label>
            <input v-model="form.email" type="email" required style="width: 100%; padding: 15px; border: 2px solid #e2e8f0; border-radius: 10px; font-size: 16px; transition: border-color 0.3s ease;" @focus="handleFocus($event)" @blur="handleBlur($event)">
          </div>
          
          <div style="margin-bottom: 25px;">
            <label style="display: block; color: #4a5568; font-weight: 600; margin-bottom: 10px; font-size: 16px;">Phone Number</label>
            <input v-model="form.phone" type="tel" style="width: 100%; padding: 15px; border: 2px solid #e2e8f0; border-radius: 10px; font-size: 16px; transition: border-color 0.3s ease;" @focus="handleFocus($event)" @blur="handleBlur($event)">
          </div>
          
          <div style="margin-bottom: 25px;">
            <label style="display: block; color: #4a5568; font-weight: 600; margin-bottom: 10px; font-size: 16px;">Message</label>
            <textarea v-model="form.message" required rows="5" style="width: 100%; padding: 15px; border: 2px solid #e2e8f0; border-radius: 10px; font-size: 16px; resize: vertical; transition: border-color 0.3s ease;" @focus="handleFocus($event)" @blur="handleBlur($event)"></textarea>
          </div>
          
          <button type="submit" style="width: 100%; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; padding: 18px; border: none; border-radius: 10px; font-size: 18px; font-weight: 600; cursor: pointer; transition: transform 0.2s ease;" @mouseover="handleButtonHover($event, true)" @mouseleave="handleButtonHover($event, false)">
            Send Message
          </button>
        </form>
      </div>

      <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 25px;">
        <div style="background: white; padding: 30px; border-radius: 15px; box-shadow: 0 5px 20px rgba(0,0,0,0.08); text-align: center;">
          <div style="font-size: 40px; margin-bottom: 15px;">📍</div>
          <h3 style="color: #667eea; font-size: 20px; margin-bottom: 10px;">Location</h3>
          <p style="color: #718096; font-size: 15px;">123 Bakery Street<br>Angeles City, Philippines</p>
        </div>
        
        <div style="background: white; padding: 30px; border-radius: 15px; box-shadow: 0 5px 20px rgba(0,0,0,0.08); text-align: center;">
          <div style="font-size: 40px; margin-bottom: 15px;">📞</div>
          <h3 style="color: #667eea; font-size: 20px; margin-bottom: 10px;">Phone</h3>
          <p style="color: #718096; font-size: 15px;">+63 123 456 7890</p>
        </div>
        
        <div style="background: white; padding: 30px; border-radius: 15px; box-shadow: 0 5px 20px rgba(0,0,0,0.08); text-align: center;">
          <div style="font-size: 40px; margin-bottom: 15px;">✉️</div>
          <h3 style="color: #667eea; font-size: 20px; margin-bottom: 10px;">Email</h3>
          <p style="color: #718096; font-size: 15px;">nashmallari@bakery.com</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Contact',
  data() {
    return {
      form: {
        name: '',
        email: '',
        phone: '',
        message: ''
      }
    }
  },
  methods: {
    handleSubmit() {
      alert('Thank you for your message! We will get back to you soon.');
      this.form = { name: '', email: '', phone: '', message: '' };
    },
    handleFocus(event) {
      event.target.style.borderColor = '#667eea';
    },
    handleBlur(event) {
      event.target.style.borderColor = '#e2e8f0';
    },
    handleButtonHover(event, isHover) {
      if (isHover) {
        event.target.style.transform = 'scale(1.02)';
      } else {
        event.target.style.transform = 'scale(1)';
      }
    }
  }
}
</script>