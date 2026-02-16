<script setup>
import { ref } from 'vue';
import { Rocket, Lock } from 'lucide-vue-next';

const emit = defineEmits(['login-success']);

const username = ref('');
const password = ref('');
const error = ref('');

const handleLogin = () => {
  if (username.value === 'cives' && password.value === '!Cives123') {
    localStorage.setItem('playground_auth', 'true');
    emit('login-success');
  } else {
    error.value = 'Invalid credentials';
    setTimeout(() => error.value = '', 3000);
  }
};
</script>

<template>
  <div class="login-container">
    <div class="glass-card">
      <div class="icon-wrapper">
        <Rocket :size="48" color="#4ade80" />
      </div>
      <h1 class="brand-title">Cives AI</h1>
      <p class="subtitle">Playground Access</p>

      <div class="input-group">
        <input 
          v-model="username" 
          type="text" 
          placeholder="Username"
          @keyup.enter="handleLogin"
        />
      </div>
      
      <div class="input-group">
        <input 
          v-model="password" 
          type="password" 
          placeholder="Password"
          @keyup.enter="handleLogin"
        />
      </div>

      <div v-if="error" class="error-msg">{{ error }}</div>

      <button @click="handleLogin" class="login-btn">
        <Lock :size="16" />
        <span>Secure Login</span>
      </button>
    </div>
  </div>
</template>

<style scoped>
.login-container {
  height: 100vh;
  width: 100vw;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  z-index: 100;
}

.glass-card {
  background: rgba(255, 255, 255, 0.03);
  backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  padding: 40px;
  border-radius: 24px;
  width: 100%;
  max-width: 400px;
  text-align: center;
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
}

.icon-wrapper {
  margin-bottom: 20px;
  display: inline-flex;
  padding: 16px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 20px;
  box-shadow: 0 0 30px rgba(74, 222, 128, 0.2);
}

.brand-title {
  font-size: 2rem;
  font-weight: 800;
  margin: 0 0 8px 0;
  background: linear-gradient(to right, #ffffff, #cbd5e1);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.subtitle {
  color: #94a3b8;
  margin-bottom: 32px;
}

.input-group {
  margin-bottom: 16px;
}

input {
  width: 100%;
  padding: 14px 16px;
  background: rgba(0, 0, 0, 0.2);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  color: white;
  font-size: 1rem;
  transition: all 0.3s ease;
  outline: none;
}

input:focus {
  border-color: #6366f1;
  background: rgba(0, 0, 0, 0.4);
  box-shadow: 0 0 0 4px rgba(99, 102, 241, 0.1);
}

.login-btn {
  width: 100%;
  padding: 14px;
  background: linear-gradient(135deg, #6366f1, #a855f7);
  border: none;
  border-radius: 12px;
  color: white;
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  transition: all 0.3s ease;
  margin-top: 8px;
}

.login-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 20px -10px #6366f1;
}

.error-msg {
  color: #ef4444;
  font-size: 0.9rem;
  margin-bottom: 16px;
  min-height: 20px;
}
</style>
