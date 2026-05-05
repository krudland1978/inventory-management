<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Set your available budget to see which items need restocking based on current stock levels.</p>
    </div>

    <!-- Budget Card -->
    <div class="card budget-card">
      <div class="budget-label">Available Budget</div>
      <div class="budget-amount">{{ formatCurrency(budget) }}</div>

      <div class="slider-wrapper">
        <input
          type="range"
          class="budget-slider"
          :min="5000"
          :max="500000"
          :step="5000"
          v-model.number="budget"
        />
        <div class="slider-bounds">
          <span>$5,000</span>
          <span>$500,000</span>
        </div>
      </div>

      <div class="utilisation-section">
        <div class="utilisation-bar-track">
          <div
            class="utilisation-bar-fill"
            :style="{ width: utilisationPct + '%' }"
          ></div>
        </div>
        <div class="utilisation-label">
          Using {{ formatCurrency(recommendations.total_cost) }} of {{ formatCurrency(budget) }}
        </div>
      </div>
    </div>

    <!-- Recommendations Section -->
    <div class="card">
      <div class="card-header">
        <h3 class="card-title">
          Recommended Items
          <span class="badge info item-count-badge">{{ recommendations.items.length }}</span>
        </h3>
      </div>

      <div v-if="loading" class="loading">Loading recommendations...</div>
      <div v-else-if="error" class="error">{{ error }}</div>
      <div v-else-if="recommendations.items.length === 0" class="empty-state">
        <div class="empty-state-title">No items need restocking within this budget.</div>
        <div class="empty-state-sub">Try increasing your budget or all items are currently adequately stocked.</div>
      </div>
      <div v-else class="table-container">
        <table class="restock-table">
          <thead>
            <tr>
              <th class="col-name">Item Name</th>
              <th class="col-sku">SKU</th>
              <th class="col-qty">Deficit Qty</th>
              <th class="col-unit">Unit Cost</th>
              <th class="col-total">Line Total</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="item in recommendations.items" :key="item.sku">
              <td class="col-name">{{ item.name }}</td>
              <td class="col-sku"><span class="sku-text">{{ item.sku }}</span></td>
              <td class="col-qty">{{ item.quantity.toLocaleString() }}</td>
              <td class="col-unit">{{ formatCurrency(item.unit_cost) }}</td>
              <td class="col-total"><strong>{{ formatCurrency(item.total_cost) }}</strong></td>
            </tr>
          </tbody>
          <tfoot>
            <tr class="total-row">
              <td colspan="4" class="total-label">Total</td>
              <td class="col-total total-value"><strong>{{ formatCurrency(recommendations.total_cost) }}</strong></td>
            </tr>
          </tfoot>
        </table>
      </div>
    </div>

    <!-- Place Order -->
    <div class="order-section">
      <div v-if="submittedOrder" class="success-panel">
        <div class="success-title">Order Submitted</div>
        <div class="success-details">
          <div class="success-row">
            <span class="success-key">Order Number</span>
            <span class="success-val">{{ submittedOrder.order_number }}</span>
          </div>
          <div class="success-row">
            <span class="success-key">Expected Delivery</span>
            <span class="success-val">{{ formatDate(submittedOrder.expected_delivery) }}</span>
          </div>
          <div class="success-row">
            <span class="success-key">Lead Time</span>
            <span class="success-val">{{ submittedOrder.lead_time_days }} days</span>
          </div>
        </div>
        <div class="success-note">
          This order will appear in the Orders tab under Restocking Orders.
        </div>
      </div>

      <button
        class="place-order-btn"
        :disabled="isOrderDisabled"
        @click="placeOrder"
      >
        {{ submitting ? 'Placing order...' : 'Place Order' }}
      </button>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const budget = ref(50000)
    const recommendations = ref({ items: [], total_cost: 0, budget: 0 })
    const loading = ref(false)
    const error = ref(null)
    const submitting = ref(false)
    const submittedOrder = ref(null)

    const utilisationPct = computed(() => {
      if (!budget.value || budget.value === 0) return 0
      const pct = (recommendations.value.total_cost / budget.value) * 100
      return Math.min(pct, 100)
    })

    const isOrderDisabled = computed(() => {
      return (
        recommendations.value.items.length === 0 ||
        submitting.value ||
        submittedOrder.value !== null
      )
    })

    const loadRecommendations = async () => {
      loading.value = true
      error.value = null
      try {
        const result = await api.getRestockingRecommendations(budget.value)
        recommendations.value = result
      } catch (err) {
        error.value = 'Failed to load recommendations. Please try again.'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      if (isOrderDisabled.value) return
      submitting.value = true
      try {
        const result = await api.placeRestockingOrder({
          items: recommendations.value.items,
          total_value: recommendations.value.total_cost
        })
        submittedOrder.value = result
      } catch (err) {
        error.value = 'Failed to place order. Please try again.'
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    const formatCurrency = (value) => {
      if (value == null) return '$0'
      return '$' + Math.round(value).toLocaleString()
    }

    const formatDate = (dateString) => {
      if (!dateString) return '--'
      const d = new Date(dateString)
      if (isNaN(d.getTime())) return dateString
      return d.toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' })
    }

    watch(budget, () => {
      // Reset submitted order when budget changes so user can place again
      submittedOrder.value = null
      loadRecommendations()
    }, { immediate: true })

    return {
      budget,
      recommendations,
      loading,
      error,
      submitting,
      submittedOrder,
      utilisationPct,
      isOrderDisabled,
      placeOrder,
      formatCurrency,
      formatDate
    }
  }
}
</script>

<style scoped>
/* ── Budget card ── */
.budget-card {
  margin-bottom: 1.25rem;
}

.budget-label {
  font-size: 0.813rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: #64748b;
  margin-bottom: 0.5rem;
}

.budget-amount {
  font-size: 2.5rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
  margin-bottom: 1.25rem;
}

/* ── Slider ── */
.slider-wrapper {
  margin-bottom: 1.25rem;
}

.budget-slider {
  -webkit-appearance: none;
  appearance: none;
  width: 100%;
  height: 6px;
  border-radius: 3px;
  background: #e2e8f0;
  outline: none;
  cursor: pointer;
  margin-bottom: 0.5rem;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
  transition: box-shadow 0.15s ease;
}

.budget-slider::-webkit-slider-thumb:hover {
  box-shadow: 0 0 0 4px rgba(37, 99, 235, 0.15);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
}

.slider-bounds {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: #94a3b8;
  font-weight: 500;
}

/* ── Utilisation bar ── */
.utilisation-section {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.utilisation-bar-track {
  width: 100%;
  height: 8px;
  background: #e2e8f0;
  border-radius: 4px;
  overflow: hidden;
}

.utilisation-bar-fill {
  height: 100%;
  background: #2563eb;
  border-radius: 4px;
  transition: width 0.3s ease;
  min-width: 0;
}

.utilisation-label {
  font-size: 0.813rem;
  color: #64748b;
  font-weight: 500;
}

/* ── Item count badge ── */
.item-count-badge {
  margin-left: 0.5rem;
  font-size: 0.75rem;
  vertical-align: middle;
}

/* ── Empty state ── */
.empty-state {
  padding: 2.5rem 1rem;
  text-align: center;
}

.empty-state-title {
  font-size: 0.938rem;
  font-weight: 600;
  color: #0f172a;
  margin-bottom: 0.375rem;
}

.empty-state-sub {
  font-size: 0.875rem;
  color: #64748b;
}

/* ── Recommendations table ── */
.restock-table {
  table-layout: fixed;
  width: 100%;
}

.col-name {
  width: 35%;
}

.col-sku {
  width: 15%;
}

.col-qty {
  width: 15%;
}

.col-unit {
  width: 15%;
}

.col-total {
  width: 20%;
}

.sku-text {
  font-family: 'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, monospace;
  font-size: 0.813rem;
  color: #64748b;
}

/* ── Total row ── */
.total-row {
  background: #f8fafc;
  border-top: 2px solid #e2e8f0;
}

.total-label {
  text-align: right;
  font-weight: 700;
  color: #0f172a;
  text-transform: uppercase;
  font-size: 0.75rem;
  letter-spacing: 0.05em;
  padding: 0.625rem 0.75rem;
}

.total-value {
  font-size: 0.938rem;
}

/* ── Order section ── */
.order-section {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 1rem;
  margin-top: 0.5rem;
}

.place-order-btn {
  background: #2563eb;
  color: white;
  font-size: 0.938rem;
  font-weight: 600;
  padding: 0.75rem 2rem;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background 0.15s ease, opacity 0.15s ease;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

/* ── Success panel ── */
.success-panel {
  width: 100%;
  background: #f0fdf4;
  border: 1px solid #86efac;
  border-radius: 10px;
  padding: 1.25rem 1.5rem;
}

.success-title {
  font-size: 1rem;
  font-weight: 700;
  color: #166534;
  margin-bottom: 0.875rem;
}

.success-details {
  display: flex;
  flex-direction: column;
  gap: 0.375rem;
  margin-bottom: 0.875rem;
}

.success-row {
  display: flex;
  gap: 0.75rem;
  font-size: 0.875rem;
}

.success-key {
  font-weight: 600;
  color: #166534;
  min-width: 140px;
}

.success-val {
  color: #15803d;
}

.success-note {
  font-size: 0.813rem;
  color: #166534;
  opacity: 0.8;
  border-top: 1px solid #bbf7d0;
  padding-top: 0.75rem;
  margin-top: 0.25rem;
}
</style>
