<script setup lang="ts">
import StepperInput from './StepperInput.vue'; // <--- NEW IMPORT

const symbol = defineModel<string>('symbol');
const buyPrice = defineModel<number | ''>('buyPrice');
const investmentBudget = defineModel<number | ''>('investmentBudget');
const qty = defineModel<number | ''>('qty');
const tradeType = defineModel<'delivery' | 'intraday'>('tradeType');

defineProps<{
  suggestedQty: number;
}>();

const applySuggestedQty = (suggestedQty: number) => {
  qty.value = suggestedQty;
};
</script>

<template>
  <div class="card trade-form">
    <h2>1. Trade Setup</h2>
    
    <div class="form-grid">
      <!-- Script Symbol -->
      <div class="input-group">
        <label for="symbol">Script Symbol</label>
        <input 
          id="symbol" 
          type="text" 
          v-model="symbol" 
          placeholder="e.g. RELIANCE or INFY" 
          autocomplete="off"
        />
      </div>

      <!-- Trade Type Toggle -->
      <div class="input-group">
        <label>Trade Type</label>
        <div class="toggle-pill">
          <button 
            type="button"
            :class="{ active: tradeType === 'delivery' }"
            @click="tradeType = 'delivery'"
          >
            Delivery
          </button>
          <button 
            type="button"
            :class="{ active: tradeType === 'intraday' }"
            @click="tradeType = 'intraday'"
          >
            Intraday
          </button>
        </div>
      </div>

      <!-- Buy Price (Using Stepper) -->
      <div class="input-group">
        <label for="buyPrice">Avg Buy Price (₹)</label>
        <StepperInput 
          id="buyPrice" 
          v-model="buyPrice" 
          :min="0" 
          :step="0.05" 
          placeholder="0.00" 
        />
      </div>

      <!-- Investment Budget -->
      <div class="input-group">
        <label for="investmentBudget">Investment Budget (₹)</label>
        <StepperInput
          id="investmentBudget"
          v-model="investmentBudget"
          :min="0"
          :step="100"
          placeholder="0"
        />
      </div>

      <!-- Quantity (Using Stepper) -->
      <div class="input-group">
        <label for="qty">Quantity</label>
        <StepperInput 
          id="qty" 
          v-model="qty" 
          :min="1" 
          :step="1" 
          placeholder="0" 
        />
        <div v-if="suggestedQty > 0" class="quantity-suggestion">
          <span>Suggested: {{ suggestedQty }} shares</span>
          <button type="button" class="use-suggestion" @click="applySuggestedQty(suggestedQty)">
            Use suggestion
          </button>
        </div>
        <span v-else-if="investmentBudget && buyPrice" class="quantity-hint">
          Budget is below the buy price.
        </span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.trade-form h2 {
  margin-bottom: var(--spacing-lg);
  color: var(--color-accent);
}

.form-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--spacing-md);
}

@media (min-width: 600px) {
  .form-grid {
    grid-template-columns: 1fr 1fr;
    gap: var(--spacing-lg);
  }
}

.input-group {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
}

.quantity-suggestion,
.quantity-hint {
  color: var(--text-muted);
  font-size: 0.8rem;
  text-align: center;
}

.quantity-suggestion {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--spacing-sm);
}

.use-suggestion {
  height: auto;
  min-height: 28px;
  padding: var(--spacing-xs) var(--spacing-sm);
  font-size: 0.75rem;
  color: var(--bg-surface);
}

/* Find the 'label' selector and update it */
label {
  font-weight: 500;
  font-size: 0.95rem;
  color: var(--text-muted);
  text-align: center; /* Center on mobile */
}

@media (min-width: 600px) {
  label {
    text-align: left; /* Left align on desktop */
  }
}

/* Also ensure the title is centered on mobile */
.trade-form h2 {
  margin-bottom: var(--spacing-lg);
  color: var(--color-accent);
  text-align: center;
}

@media (min-width: 600px) {
  .trade-form h2 {
    text-align: left;
  }
}

/* Custom Pill Toggle styling replacing standard radio buttons */
.toggle-pill {
  display: flex;
  background-color: var(--color-border);
  border-radius: var(--radius-md);
  padding: 4px;
}

.toggle-pill button {
  flex: 1;
  background-color: transparent;
  color: var(--text-muted);
  border-radius: calc(var(--radius-md) - 4px);
  padding: var(--spacing-sm);
  font-size: 0.95rem;
  box-shadow: none;
}

.toggle-pill button:hover {
  opacity: 1;
  color: var(--text-main);
}

.toggle-pill button.active {
  background-color: var(--bg-surface);
  color: var(--text-main);
  box-shadow: var(--shadow-sm);
  font-weight: 700;
}
</style>