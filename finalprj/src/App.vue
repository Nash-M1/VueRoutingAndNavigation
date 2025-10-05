<template>
  <div id="app">
    <nav style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 0; box-shadow: 0 2px 10px rgba(0,0,0,0.1); position: sticky; top: 0; z-index: 100;">
      <ul style="list-style: none; margin: 0; padding: 0; display: flex; justify-content: center; align-items: center;">
        <li style="margin: 0;">
          <router-link to="/" style="display: block; color: white; text-decoration: none; padding: 18px 32px; font-family: 'Segoe UI', Tahoma, sans-serif; font-weight: 500; font-size: 16px; transition: all 0.3s ease; border-bottom: 3px solid transparent;" @mouseover="handleHover($event, true)" @mouseleave="handleHover($event, false)">Home</router-link>
        </li>
        <li style="margin: 0;">
          <router-link to="/gallery" style="display: block; color: white; text-decoration: none; padding: 18px 32px; font-family: 'Segoe UI', Tahoma, sans-serif; font-weight: 500; font-size: 16px; transition: all 0.3s ease; border-bottom: 3px solid transparent;" @mouseover="handleHover($event, true)" @mouseleave="handleHover($event, false)">Gallery</router-link>
        </li>
        <li style="margin: 0;">
          <router-link to="/about" style="display: block; color: white; text-decoration: none; padding: 18px 32px; font-family: 'Segoe UI', Tahoma, sans-serif; font-weight: 500; font-size: 16px; transition: all 0.3s ease; border-bottom: 3px solid transparent;" @mouseover="handleHover($event, true)" @mouseleave="handleHover($event, false)">About</router-link>
        </li>
        <li style="margin: 0;">
          <router-link to="/contact" style="display: block; color: white; text-decoration: none; padding: 18px 32px; font-family: 'Segoe UI', Tahoma, sans-serif; font-weight: 500; font-size: 16px; transition: all 0.3s ease; border-bottom: 3px solid transparent;" @mouseover="handleHover($event, true)" @mouseleave="handleHover($event, false)">Contact</router-link>
        </li>
      </ul>
    </nav>
    <router-view/>
  </div>
</template>

<script>
export default {
  name: 'App',
  methods: {
    handleHover(event, isHover) {
      if (isHover) {
        event.target.style.backgroundColor = 'rgba(255,255,255,0.15)';
        event.target.style.borderBottomColor = 'white';
      } else {
        event.target.style.backgroundColor = 'transparent';
        event.target.style.borderBottomColor = 'transparent';
      }
    }
  }
}
</script>

<style>
#app {
  font-family: 'Segoe UI', Tahoma, sans-serif;
  margin: 0;
  padding: 0;
}

body {
  margin: 0;
  padding: 0;
}

.router-link-active {
  background-color: rgba(255,255,255,0.2) !important;
  border-bottom: 3px solid white !important;
}
</style>