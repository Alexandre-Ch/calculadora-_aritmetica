<script setup>
import { ref, computed } from 'vue'

const num1 = ref(0)
const num2 = ref(0)
const operation = ref('add')

const result = computed(() => {
  const a = parseFloat(num1.value) || 0
  const b = parseFloat(num2.value) || 0
  switch (operation.value) {
    case 'add':
      return a + b
    case 'subtract':
      return a - b
    case 'multiply':
      return a * b
    case 'divide':
      return b !== 0 ? a / b : 'Erro: Divisão por zero'
    default:
      return 0
  }
})
</script>

<template>
  <div id="app">
    <div class="calculator">
      <h1>Calculadora Aritmética</h1>
      <div class="input-group">
        <label for="num1">Número 1:</label>
        <input id="num1" v-model="num1" type="number" class="input-field" />
      </div>
      <div class="input-group">
        <label for="operation">Operação:</label>
        <select id="operation" v-model="operation" class="input-field">
          <option value="add">+</option>
          <option value="subtract">-</option>
          <option value="multiply">*</option>
          <option value="divide">/</option>
        </select>
      </div>
      <div class="input-group">
        <label for="num2">Número 2:</label>
        <input id="num2" v-model="num2" type="number" class="input-field" />
      </div>
      <div class="result">
        <p>Resultado: <span>{{ result }}</span></p>
      </div>
    </div>
  </div>
</template>

<style scoped>
#app {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f0f23 100%);
  color: #e2e8f0;
  margin: 0;
}

.calculator {
  background: #2d3748;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
  padding: 40px;
  max-width: 400px;
  width: 100%;
  text-align: center;
}

h1 {
  color: #e2e8f0;
  margin-bottom: 30px;
  font-size: 2em;
  font-weight: 600;
}

.input-group {
  margin-bottom: 20px;
  text-align: left;
}

label {
  display: block;
  margin-bottom: 5px;
  font-weight: 500;
  color: #cbd5e0;
}

.input-field {
  width: 100%;
  padding: 12px;
  border: 2px solid #4a5568;
  border-radius: 8px;
  font-size: 16px;
  transition: border-color 0.3s ease;
  box-sizing: border-box;
  background-color: #1a202c;
  color: #e2e8f0;
}

.input-field:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.3);
}

select.input-field {
  cursor: pointer;
}

.result {
  margin-top: 30px;
  padding: 20px;
  background: #1a202c;
  border-radius: 8px;
  border: 1px solid #4a5568;
}

.result p {
  font-size: 1.2em;
  margin: 0;
  color: #cbd5e0;
}

.result span {
  font-weight: bold;
  color: #667eea;
  font-size: 1.5em;
}
</style>
