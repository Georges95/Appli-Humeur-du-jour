<template>
  <div class="page">
    <div class="app-card">
      <header class="header">
        <div>
          <p class="eyebrow">Vue 3 + Composition API</p>
          <h1>Mon tableau de bord humeur du jour</h1>
          <p class="subtitle">
            Une mini application sympa avec sélection d'humeur, citation, objectif du jour et statistiques.
          </p>
        </div>
      </header>

      <section class="mood-grid">
        <button
          v-for="mood in moods"
          :key="mood.id"
          class="mood-button"
          :class="{ active: selectedMood.id === mood.id }"
          @click="selectMood(mood)"
        >
          <span class="emoji">{{ mood.emoji }}</span>
          <span class="label">{{ mood.label }}</span>
        </button>
      </section>

      <section class="content-grid">
        <article class="panel highlight">
          <h2>Humeur sélectionnée</h2>
          <div class="mood-summary">
            <div class="big-emoji">{{ selectedMood.emoji }}</div>
            <div>
              <p class="big-label">{{ selectedMood.label }}</p>
              <p class="description">{{ selectedMood.description }}</p>
            </div>
          </div>
        </article>

        <article class="panel">
          <h2>Citation du moment</h2>
          <p class="quote">“{{ currentQuote.text }}”</p>
          <p class="author">— {{ currentQuote.author }}</p>
          <button class="secondary-btn" @click="changeQuote">Changer la citation</button>
        </article>

        <article class="panel">
          <h2>Objectif du jour</h2>
          <form @submit.prevent="saveGoal">
            <label for="goal" class="field-label">Mon objectif principal</label>
            <input
              id="goal"
              v-model.trim="goalInput"
              type="text"
              placeholder="Exemple : terminer mon composant Vue"
            />
            <div class="button-row">
              <button type="submit">Enregistrer</button>
              <button type="button" class="secondary-btn" @click="resetGoal">Réinitialiser</button>
            </div>
          </form>
          <p v-if="savedGoal" class="goal-preview">
            Objectif enregistré : <strong>{{ savedGoal }}</strong>
          </p>
          <p v-else class="muted">Aucun objectif enregistré pour le moment.</p>
        </article>

        <article class="panel stats-panel">
          <h2>Mes petites statistiques</h2>
          <div class="stats-grid">
            <div class="stat-box">
              <span class="stat-number">{{ moodChangeCount }}</span>
              <span class="stat-label">changement(s) d'humeur</span>
            </div>
            <div class="stat-box">
              <span class="stat-number">{{ quoteChangeCount }}</span>
              <span class="stat-label">citation(s) affichée(s)</span>
            </div>
          </div>
        </article>
      </section>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const moods = [
  {
    id: 1,
    emoji: '😄',
    label: 'Motivé',
    description: 'Tu sembles plein d’énergie et prêt à avancer sur tes projets.'
  },
  {
    id: 2,
    emoji: '😌',
    label: 'Calme',
    description: 'Une bonne journée pour travailler sereinement et avec méthode.'
  },
  {
    id: 3,
    emoji: '😴',
    label: 'Fatigué',
    description: 'Tu peux avancer doucement et te concentrer sur une petite tâche importante.'
  },
  {
    id: 4,
    emoji: '🔥',
    label: 'Déterminé',
    description: 'C’est le bon moment pour attaquer une tâche difficile.'
  }
]

const quotes = [
  {
    text: 'Le meilleur moyen de progresser est de pratiquer un peu chaque jour.',
    author: 'Inconnu'
  },
  {
    text: 'La discipline finit souvent là où la motivation commence à faiblir.',
    author: 'Inconnu'
  },
  {
    text: 'Chaque petit pas répété devient un vrai changement sur le long terme.',
    author: 'Inconnu'
  },
  {
    text: 'Comprendre lentement vaut mieux que copier rapidement sans comprendre.',
    author: 'Inconnu'
  }
]

const selectedMood = ref(moods[0])
const currentQuote = ref(quotes[0])
const goalInput = ref('')
const savedGoal = ref('Apprendre quelque chose de nouveau en Vue 3.')
const moodChangeCount = ref(0)
const quoteChangeCount = ref(1)

function selectMood(mood) {
  selectedMood.value = mood
  moodChangeCount.value++
}

function changeQuote() {
  const randomIndex = Math.floor(Math.random() * quotes.length)
  currentQuote.value = quotes[randomIndex]
  quoteChangeCount.value++
}

function saveGoal() {
  if (!goalInput.value) return
  savedGoal.value = goalInput.value
  goalInput.value = ''
}

function resetGoal() {
  goalInput.value = ''
  savedGoal.value = ''
}
</script>

<style scoped>
* {
  box-sizing: border-box;
}

:global(body) {
  margin: 0;
}

.page {
  min-height: 100vh;
  padding: 32px 16px;
  background: linear-gradient(135deg, #eff6ff 0%, #fdf2f8 100%);
  font-family: Arial, Helvetica, sans-serif;
}

.app-card {
  width: 100%;
  max-width: 1100px;
  margin: 0 auto;
  background: rgba(255, 255, 255, 0.88);
  backdrop-filter: blur(8px);
  border-radius: 24px;
  padding: 28px;
  box-shadow: 0 20px 50px rgba(15, 23, 42, 0.10);
}

.header {
  margin-bottom: 24px;
}

.eyebrow {
  margin: 0 0 8px;
  font-size: 14px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: #2563eb;
}

h1 {
  margin: 0 0 10px;
  font-size: 34px;
  line-height: 1.2;
  color: #0f172a;
}

.subtitle {
  margin: 0;
  color: #475569;
  line-height: 1.6;
}

.mood-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 12px;
  margin-bottom: 24px;
}

.mood-button {
  border: none;
  border-radius: 18px;
  padding: 18px 14px;
  background: #ffffff;
  box-shadow: 0 8px 22px rgba(15, 23, 42, 0.06);
  cursor: pointer;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.mood-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 24px rgba(15, 23, 42, 0.10);
}

.mood-button.active {
  outline: 2px solid #2563eb;
  background: #eff6ff;
}

.emoji {
  font-size: 32px;
}

.label {
  font-weight: 700;
  color: #1e293b;
}

.content-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
}

.panel {
  background: #ffffff;
  border-radius: 20px;
  padding: 20px;
  box-shadow: 0 8px 22px rgba(15, 23, 42, 0.06);
}

.highlight {
  background: linear-gradient(135deg, #ecfeff 0%, #eef2ff 100%);
}

h2 {
  margin-top: 0;
  margin-bottom: 16px;
  font-size: 20px;
  color: #0f172a;
}

.mood-summary {
  display: flex;
  align-items: center;
  gap: 16px;
}

.big-emoji {
  font-size: 56px;
}

.big-label {
  margin: 0 0 8px;
  font-size: 22px;
  font-weight: 700;
  color: #0f172a;
}

.description,
.quote,
.author,
.muted,
.goal-preview {
  margin: 0;
  line-height: 1.7;
  color: #475569;
}

.quote {
  margin-bottom: 12px;
  font-size: 18px;
  color: #1e293b;
}

.author {
  margin-bottom: 16px;
  font-style: italic;
}

.field-label {
  display: block;
  margin-bottom: 8px;
  font-weight: 700;
  color: #1e293b;
}

input {
  width: 100%;
  padding: 12px 14px;
  border: 1px solid #cbd5e1;
  border-radius: 12px;
  font-size: 15px;
  margin-bottom: 14px;
}

button {
  border: none;
  border-radius: 12px;
  padding: 12px 16px;
  cursor: pointer;
  background: #2563eb;
  color: white;
  font-weight: 700;
}

.secondary-btn {
  background: #e2e8f0;
  color: #1e293b;
}

.button-row {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.goal-preview {
  margin-top: 14px;
}

.stats-panel {
  grid-column: 1 / -1;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 14px;
}

.stat-box {
  padding: 18px;
  border-radius: 16px;
  background: #f8fafc;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.stat-number {
  font-size: 30px;
  font-weight: 700;
  color: #2563eb;
}

.stat-label {
  color: #475569;
}

@media (max-width: 760px) {
  .app-card {
    padding: 20px;
  }

  .content-grid {
    grid-template-columns: 1fr;
  }

  h1 {
    font-size: 28px;
  }

  .mood-summary {
    align-items: flex-start;
  }
}
</style>

