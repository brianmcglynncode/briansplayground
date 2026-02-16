<script setup>
import { computed } from 'vue';
import { ExternalLink } from 'lucide-vue-next';
import * as LucideIcons from 'lucide-vue-next';

const props = defineProps({
  title: String,
  description: String,
  url: String,
  icon: String,
  color: { type: String, default: '#ffffff' }
});

const IconComponent = computed(() => {
  return LucideIcons[props.icon] || LucideIcons.LayoutGrid;
});

const glowStyle = computed(() => ({
  '--glow-color': props.color
}));
</script>

<template>
  <a :href="url" target="_blank" class="app-card" :style="glowStyle">
    <div class="card-content">
      <div class="icon-wrapper">
        <component :is="IconComponent" :size="48" :stroke-width="1.5" />
      </div>
      <div class="text-content">
        <h3>{{ title }}</h3>
        <p>{{ description }}</p>
      </div>
      <div class="hover-indicator">
        <span class="launch-text">Launch App</span>
        <ExternalLink :size="16" />
      </div>
    </div>
    <div class="glow-bg"></div>
  </a>
</template>

<style scoped>
.app-card {
  position: relative;
  display: block;
  text-decoration: none;
  color: white;
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 24px;
  overflow: hidden;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  backdrop-filter: blur(10px);
  height: 100%;
}

.card-content {
  position: relative;
  z-index: 2;
  padding: 32px;
  height: 100%;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.icon-wrapper {
  width: 80px;
  height: 80px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--glow-color);
  transition: transform 0.4s ease, background 0.4s ease;
}

h3 {
  margin: 0;
  font-size: 1.5rem;
  font-weight: 700;
  letter-spacing: -0.02em;
}

p {
  margin: 0;
  font-size: 0.95rem;
  color: rgba(255, 255, 255, 0.6);
  line-height: 1.5;
  flex-grow: 1;
}

.hover-indicator {
  margin-top: auto;
  display: flex;
  align-items: center;
  gap: 8px;
  opacity: 0;
  transform: translateY(10px);
  transition: all 0.3s ease;
  color: var(--glow-color);
  font-weight: 600;
  font-size: 0.9rem;
}

.glow-bg {
  position: absolute;
  top: 0; left: 0; right: 0; bottom: 0;
  background: radial-gradient(circle at 50% 0%, var(--glow-color), transparent 70%);
  opacity: 0;
  z-index: 1;
  transition: opacity 0.4s ease;
  mix-blend-mode: screen;
  pointer-events: none;
}

/* Hover Effects */
.app-card:hover {
  transform: translateY(-8px) scale(1.02);
  border-color: rgba(255, 255, 255, 0.3);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4);
}

.app-card:hover .glow-bg {
  opacity: 0.15;
}

.app-card:hover .icon-wrapper {
  transform: scale(1.1) rotate(-5deg);
  background: rgba(255, 255, 255, 0.1);
  box-shadow: 0 0 30px var(--glow-color); /* Neon glow */
}

.app-card:hover .hover-indicator {
  opacity: 1;
  transform: translateY(0);
}
</style>
