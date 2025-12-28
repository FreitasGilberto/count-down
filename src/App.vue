<template>
  <div class="countdown-container">
    <div class="countdown-header">
      <h1 class="title">{{ config.title }}</h1>
      <p class="description">{{ config.description }}</p>
    </div>
    
    <div class="countdown-display">
      <div class="time-unit">
        <div class="time-value">{{ timeLeft.days }}</div>
        <div class="time-label">Días</div>
      </div>
      
      <div class="separator">:</div>
      
      <div class="time-unit">
        <div class="time-value">{{ formatNumber(timeLeft.hours) }}</div>
        <div class="time-label">Horas</div>
      </div>
      
      <div class="separator">:</div>
      
      <div class="time-unit">
        <div class="time-value">{{ formatNumber(timeLeft.minutes) }}</div>
        <div class="time-label">Minutos</div>
      </div>
      
      <div class="separator">:</div>
      
      <div class="time-unit">
        <div class="time-value">{{ formatNumber(timeLeft.seconds) }}</div>
        <div class="time-label">Segundos</div>
      </div>
    </div>

    <div class="target-date">
      22 de Diciembre, 2026
    </div>
  </div>
</template>

<script>
import { ref, onMounted, onUnmounted } from 'vue'

export default {
  name: 'App',
  setup() {
    const config = ref({
      targetDate: '2026-12-22T00:00:00',
      title: 'Fin de la Rural',
      description: 'Cuenta regresiva hasta el fin del servicio'
    })
    
    const timeLeft = ref({
      days: 0,
      hours: 0,
      minutes: 0,
      seconds: 0
    })

    let intervalId = null

    const loadConfig = async () => {
      try {
        const response = await fetch('/config.json')
        const data = await response.json()
        config.value = data
      } catch (error) {
        console.error('Error loading config:', error)
      }
    }

    const calculateTimeLeft = () => {
      const now = new Date().getTime()
      const target = new Date(config.value.targetDate).getTime()
      const difference = target - now

      if (difference > 0) {
        timeLeft.value = {
          days: Math.floor(difference / (1000 * 60 * 60 * 24)),
          hours: Math.floor((difference / (1000 * 60 * 60)) % 24),
          minutes: Math.floor((difference / 1000 / 60) % 60),
          seconds: Math.floor((difference / 1000) % 60)
        }
      } else {
        timeLeft.value = {
          days: 0,
          hours: 0,
          minutes: 0,
          seconds: 0
        }
      }
    }

    const formatNumber = (num) => {
      return num.toString().padStart(2, '0')
    }

    onMounted(async () => {
      await loadConfig()
      calculateTimeLeft()
      intervalId = setInterval(calculateTimeLeft, 1000)
    })

    onUnmounted(() => {
      if (intervalId) {
        clearInterval(intervalId)
      }
    })

    return {
      config,
      timeLeft,
      formatNumber
    }
  }
}
</script>

<style scoped>
.countdown-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  padding: 2rem;
  background: #000;
}

.countdown-header {
  text-align: center;
  margin-bottom: 4rem;
  animation: fadeIn 1s ease-in;
}

.title {
  font-size: 3rem;
  font-weight: 600;
  letter-spacing: -0.02em;
  margin-bottom: 0.5rem;
  color: #fff;
}

.description {
  font-size: 1.25rem;
  font-weight: 400;
  color: rgba(255, 255, 255, 0.6);
  letter-spacing: -0.01em;
}

.countdown-display {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 3rem;
  animation: fadeIn 1.2s ease-in;
}

.time-unit {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
}

.time-value {
  font-size: 8rem;
  font-weight: 200;
  line-height: 1;
  font-variant-numeric: tabular-nums;
  letter-spacing: -0.03em;
  color: #fff;
  text-shadow: 0 0 40px rgba(255, 255, 255, 0.1);
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.time-label {
  font-size: 0.875rem;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: rgba(255, 255, 255, 0.5);
}

.separator {
  font-size: 6rem;
  font-weight: 200;
  color: rgba(255, 255, 255, 0.3);
  margin: 0 0.5rem;
  line-height: 1;
  padding-bottom: 2rem;
}

.target-date {
  font-size: 1.125rem;
  font-weight: 500;
  color: rgba(255, 255, 255, 0.4);
  letter-spacing: -0.01em;
  animation: fadeIn 1.4s ease-in;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Responsive Design */
@media (max-width: 768px) {
  .title {
    font-size: 2rem;
  }

  .description {
    font-size: 1rem;
  }

  .time-value {
    font-size: 4rem;
  }

  .separator {
    font-size: 3rem;
    margin: 0 0.25rem;
  }

  .time-label {
    font-size: 0.75rem;
  }

  .countdown-display {
    gap: 0.5rem;
  }

  .target-date {
    font-size: 1rem;
  }
}

@media (max-width: 480px) {
  .countdown-header {
    margin-bottom: 2rem;
  }

  .title {
    font-size: 1.5rem;
  }

  .description {
    font-size: 0.875rem;
  }

  .time-value {
    font-size: 3rem;
  }

  .separator {
    font-size: 2rem;
    padding-bottom: 1rem;
  }

  .time-label {
    font-size: 0.625rem;
  }
}
</style>
