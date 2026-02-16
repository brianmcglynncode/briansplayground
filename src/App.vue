<script setup>
import { ref } from 'vue';
import AppCard from './components/AppCard.vue';
import { Rocket } from 'lucide-vue-next';

// Placeholder Apps - User will update URLs later
const apps = ref([
  {
    id: 1,
    title: 'Legislate',
    description: 'Advanced SHURE MXW conferencing control system for legislative environments.',
    url: 'https://shureui-production.up.railway.app', // Placeholder, user will likely update
    icon: 'Mic2', // Lucide icon name
    color: '#4ade80' // Green
  },
  {
    id: 2,
    title: 'Executive Dashboard',
    description: 'Coming Soon: Real-time analytics and KPI monitoring for executive meetings.',
    url: '#',
    icon: 'BarChart3',
    color: '#818cf8' // Indigo
  },
  {
    id: 3,
    title: 'Translation Bridge',
    description: 'Coming Soon: Real-time multi-language translation service for global conferences.',
    url: '#',
    icon: 'Languages',
    color: '#f472b6' // Pink
  },
  {
    id: 4,
    title: 'Teams Interop',
    description: 'Coming Soon: Seamless integration with Microsoft Teams for hybrid meetings.',
    url: '#',
    icon: 'Video',
    color: '#60a5fa' // Blue
  }
]);
</script>

<template>
  <div class="playground-container">
    <div class="bg-grad-1"></div>
    <div class="bg-grad-2"></div>
    
    <header class="header">
      <div class="brand">
        <div class="logo-box">
          <Rocket :size="28" color="#fff" />
        </div>
        <h1>Brian's Playground</h1>
      </div>
      <p class="subtitle">Launchpad for innovative web applications & prototypes.</p>
    </header>

    <main class="grid-container">
      <AppCard 
        v-for="app in apps" 
        :key="app.id"
        v-bind="app"
      />
    </main>

    <footer class="footer">
      <p>© 2026 Brian's Playground. Deployed on Railway.</p>
    </footer>
  </div>
</template>

<style scoped>
.playground-container {
  min-height: 100vh;
  width: 100%;
  padding: 60px 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  overflow-x: hidden;
  position: relative;
}

/* Dynamic Backgrounds */
.bg-grad-1, .bg-grad-2 {
  position: fixed;
  width: 800px; height: 800px;
  border-radius: 50%;
  filter: blur(100px);
  z-index: -1;
  opacity: 0.4;
  animation: float 20s infinite ease-in-out;
}
.bg-grad-1 {
  top: -200px; left: -200px;
  background: #4ade80;
  animation-delay: 0s;
}
.bg-grad-2 {
  bottom: -200px; right: -200px;
  background: #818cf8;
  animation-delay: -10s;
}

@keyframes float {
  0% { transform: translate(0, 0) scale(1); }
  33% { transform: translate(50px, 100px) scale(1.1); }
  66% { transform: translate(-50px, 50px) scale(0.9); }
  100% { transform: translate(0, 0) scale(1); }
}

.header {
  text-align: center;
  margin-bottom: 80px;
  z-index: 10;
}

.brand {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  margin-bottom: 16px;
}

.logo-box {
  width: 56px; height: 56px;
  background: linear-gradient(135deg, #4ade80, #818cf8);
  border-radius: 16px;
  display: flex; align-items: center; justify-content: center;
  box-shadow: 0 10px 25px rgba(129, 140, 248, 0.4);
}

h1 {
  font-size: 3.5rem;
  font-weight: 800;
  margin: 0;
  background: linear-gradient(to right, #ffffff, #cbd5e1);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  letter-spacing: -0.03em;
}

.subtitle {
  font-size: 1.2rem;
  color: #94a3b8;
  font-weight: 500;
  max-width: 600px;
  margin: 0 auto;
}

.grid-container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
  gap: 32px;
  width: 100%;
  max-width: 1200px;
  z-index: 10;
  padding-bottom: 60px;
}

.footer {
  margin-top: auto;
  color: rgba(255, 255, 255, 0.3);
  font-size: 0.9rem;
}
</style>
