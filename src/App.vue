<script setup>
import { ref, onMounted } from 'vue';
import AppCard from './components/AppCard.vue';
import LoginView from './components/LoginView.vue';
import { Rocket } from 'lucide-vue-next';

const isAuthenticated = ref(false);

onMounted(() => {
  if (localStorage.getItem('playground_auth') === 'true') {
    isAuthenticated.value = true;
  }
});

const handleLoginSuccess = () => {
  isAuthenticated.value = true;
};

const apps = ref([
  {
    id: 1,
    title: 'Shure Controller',
    description: 'Advanced SHURE MXW conferencing control system for legislative environments.',
    url: 'https://shureui.up.railway.app/',
    icon: 'Mic2',
    color: '#4ade80' // Green
  },
  {
    id: 2,
    title: 'Log Analyser',
    description: 'WebRTC Log Analyser. Deep dive into connection statistics and errors.',
    url: 'https://clientloganalyzer.up.railway.app/',
    icon: 'FileSearch',
    color: '#f472b6' // Pink
  },
  {
    id: 3,
    title: 'PSTN -> SIP',
    description: 'A bridge from PSTN to SIP. Seamless telephony integration.',
    url: 'https://legislatevoice.up.railway.app/',
    icon: 'PhoneForwarded',
    color: '#60a5fa' // Blue
  }
]);
</script>

<template>
  <div class="playground-container">
    <div class="bg-grad-1"></div>
    <div class="bg-grad-2"></div>
    
    <!-- Login Screen -->
    <LoginView v-if="!isAuthenticated" @login-success="handleLoginSuccess" />

    <!-- Main Dashboard -->
    <div v-else class="center-wrapper">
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
  </div>
</template>

<style scoped>
.playground-container {
  min-height: 100vh;
  width: 100vw;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow-x: hidden;
  padding: 40px 20px;
  box-sizing: border-box;
}

.center-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  flex: 1;
  width: 100%;
  max-width: 1200px;
  z-index: 10;
  animation: fadeIn 0.5s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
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
  margin-bottom: 60px;
  display: flex;
  flex-direction: column;
  align-items: center;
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
  text-align: center;
}

.subtitle {
  font-size: 1.2rem;
  color: #94a3b8;
  font-weight: 500;
  max-width: 600px;
  margin: 0 auto;
  text-align: center;
}

.grid-container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 32px;
  width: 100%;
}

.grid-container > * {
  flex: 0 1 340px;
  max-width: 380px;
}

.footer {
  margin-top: auto;
  color: rgba(255, 255, 255, 0.3);
  font-size: 0.9rem;
  text-align: center;
  width: 100%;
  padding-top: 40px;
}
</style>
