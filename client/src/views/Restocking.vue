<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.description') }}</p>
    </div>

    <div v-if="loading" class="loading">{{ t('common.loading') }}</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>

      <!-- Success Banner -->
      <div v-if="successMessage" class="success-banner">
        {{ successMessage }}
      </div>

      <!-- Budget Section -->
      <div class="card budget-card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.budgetLabel') }}</h3>
          <span class="budget-amount">${{ budget.toLocaleString() }}</span>
        </div>
        <div class="budget-controls">
          <input
            type="range"
            min="10000"
            max="500000"
            step="10000"
            v-model.number="budget"
            class="budget-slider"
          />
          <div class="budget-range-labels">
            <span>$10,000</span>
            <span>$500,000</span>
          </div>
        </div>
        <div class="budget-bar-container">
          <div
            class="budget-bar-fill"
            :class="{ 'over-budget': totalSelectedCost > budget }"
            :style="{ width: Math.min((totalSelectedCost / budget) * 100, 100) + '%' }"
          ></div>
        </div>
        <div class="budget-stats">
          <div class="budget-stat">
            <div class="budget-stat-label">{{ t('restocking.budgetUsed') }}</div>
            <div class="budget-stat-value" :class="{ 'over-budget-text': totalSelectedCost > budget }">
              ${{ totalSelectedCost.toLocaleString() }}
            </div>
          </div>
          <div class="budget-stat">
            <div class="budget-stat-label">{{ t('restocking.remainingBudget') }}</div>
            <div class="budget-stat-value" :class="{ 'over-budget-text': remainingBudget < 0 }">
              ${{ remainingBudget.toLocaleString() }}
            </div>
          </div>
          <div class="budget-stat">
            <div class="budget-stat-label">{{ t('restocking.totalCost') }}</div>
            <div class="budget-stat-value">${{ totalSelectedCost.toLocaleString() }}</div>
          </div>
        </div>
      </div>

      <!-- Recommendations Table -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.recommendations') }}</h3>
          <p class="card-description">{{ t('restocking.recommendationsDesc') }}</p>
        </div>
        <div v-if="recommendedItems.length === 0" class="no-items">
          {{ t('restocking.noItems') }}
        </div>
        <div v-else class="table-container">
          <table class="restocking-table">
            <thead>
              <tr>
                <th class="col-check"></th>
                <th class="col-sku">{{ t('restocking.table.sku') }}</th>
                <th class="col-name">{{ t('restocking.table.itemName') }}</th>
                <th class="col-trend">{{ t('restocking.table.trend') }}</th>
                <th class="col-num">{{ t('restocking.table.currentDemand') }}</th>
                <th class="col-num">{{ t('restocking.table.forecastedDemand') }}</th>
                <th class="col-num">{{ t('restocking.table.quantity') }}</th>
                <th class="col-num">{{ t('restocking.table.unitCost') }}</th>
                <th class="col-num">{{ t('restocking.table.totalCost') }}</th>
                <th class="col-lead">{{ t('restocking.table.leadTime') }}</th>
                <th class="col-delivery">{{ t('restocking.table.estDelivery') }}</th>
              </tr>
            </thead>
            <tbody>
              <tr
                v-for="item in recommendedItems"
                :key="item.item_sku"
                :class="{ 'dimmed-row': !item.fitsInBudget }"
              >
                <td class="col-check">
                  <input
                    type="checkbox"
                    :checked="selectedSkus.has(item.item_sku)"
                    @change="toggleSelection(item.item_sku)"
                  />
                </td>
                <td class="col-sku"><strong>{{ item.item_sku }}</strong></td>
                <td class="col-name">{{ item.item_name }}</td>
                <td class="col-trend">
                  <span :class="['badge', getTrendBadgeClass(item.trend)]">
                    {{ item.trend }}
                  </span>
                </td>
                <td class="col-num">{{ item.current_demand }}</td>
                <td class="col-num"><strong>{{ item.forecasted_demand }}</strong></td>
                <td class="col-num">{{ item.forecasted_demand }}</td>
                <td class="col-num">${{ item.unit_cost.toLocaleString() }}</td>
                <td class="col-num">
                  <span v-if="!item.fitsInBudget" class="over-budget-note">
                    ${{ (item.unit_cost * item.forecasted_demand).toLocaleString() }} — Over budget
                  </span>
                  <span v-else>
                    ${{ (item.unit_cost * item.forecasted_demand).toLocaleString() }}
                  </span>
                </td>
                <td class="col-lead">{{ getLeadTime(item.item_sku) }} days</td>
                <td class="col-delivery">{{ getEstimatedDelivery(item.item_sku) }}</td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- Place Order Button -->
        <div class="order-actions">
          <button
            class="place-order-btn"
            :disabled="selectedSkus.size === 0 || totalSelectedCost > budget"
            @click="placeOrder"
            :class="{ 'btn-disabled': selectedSkus.size === 0 || totalSelectedCost > budget }"
          >
            {{ t('restocking.placeOrder') }}
          </button>
          <span v-if="totalSelectedCost > budget" class="order-warning">
            Total cost exceeds budget. Deselect items to proceed.
          </span>
        </div>
      </div>

    </div>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { t } = useI18n()

    const loading = ref(true)
    const error = ref(null)
    const forecastItems = ref([])
    const budget = ref(100000)
    const selectedSkus = ref(new Set())
    const successMessage = ref(null)
    let successTimer = null

    // Compute lead time deterministically from SKU
    const getLeadTime = (sku) => {
      return (sku.charCodeAt(0) + sku.charCodeAt(sku.length - 1)) % 15 + 7
    }

    // Compute estimated delivery as YYYY-MM-DD string
    const getEstimatedDelivery = (sku) => {
      const leadDays = getLeadTime(sku)
      const delivery = new Date()
      delivery.setDate(delivery.getDate() + leadDays)
      const y = delivery.getFullYear()
      const m = String(delivery.getMonth() + 1).padStart(2, '0')
      const d = String(delivery.getDate()).padStart(2, '0')
      return `${y}-${m}-${d}`
    }

    // Prioritize items: increasing > stable > decreasing, then by total cost ascending
    const trendOrder = { increasing: 0, stable: 1, decreasing: 2 }

    const sortedItems = computed(() => {
      return [...forecastItems.value].sort((a, b) => {
        const trendA = trendOrder[a.trend] ?? 3
        const trendB = trendOrder[b.trend] ?? 3
        if (trendA !== trendB) return trendA - trendB
        const costA = a.unit_cost * a.forecasted_demand
        const costB = b.unit_cost * b.forecasted_demand
        return costA - costB
      })
    })

    // Greedy fit: mark items that fit in budget
    const recommendedItems = computed(() => {
      let remaining = budget.value
      return sortedItems.value.map(item => {
        const totalCost = item.unit_cost * item.forecasted_demand
        const fitsInBudget = totalCost <= remaining
        if (fitsInBudget) {
          remaining -= totalCost
        }
        return { ...item, fitsInBudget }
      })
    })

    // Reset selected SKUs when budget changes to auto-fitted set
    watch(budget, () => {
      const fitted = new Set()
      recommendedItems.value.forEach(item => {
        if (item.fitsInBudget) fitted.add(item.item_sku)
      })
      selectedSkus.value = fitted
    })

    // After data loads, set initial selection
    watch(forecastItems, () => {
      const fitted = new Set()
      recommendedItems.value.forEach(item => {
        if (item.fitsInBudget) fitted.add(item.item_sku)
      })
      selectedSkus.value = fitted
    })

    const totalSelectedCost = computed(() => {
      return recommendedItems.value
        .filter(item => selectedSkus.value.has(item.item_sku))
        .reduce((sum, item) => sum + item.unit_cost * item.forecasted_demand, 0)
    })

    const remainingBudget = computed(() => {
      return budget.value - totalSelectedCost.value
    })

    const toggleSelection = (sku) => {
      const next = new Set(selectedSkus.value)
      if (next.has(sku)) {
        next.delete(sku)
      } else {
        next.add(sku)
      }
      selectedSkus.value = next
    }

    const getTrendBadgeClass = (trend) => {
      const map = { increasing: 'increasing', stable: 'stable', decreasing: 'decreasing' }
      return map[trend] || 'info'
    }

    const placeOrder = async () => {
      if (selectedSkus.value.size === 0 || totalSelectedCost.value > budget.value) return

      const selectedItems = recommendedItems.value
        .filter(item => selectedSkus.value.has(item.item_sku))
        .map(item => ({
          sku: item.item_sku,
          item_name: item.item_name,
          quantity: item.forecasted_demand,
          unit_cost: item.unit_cost,
          lead_time_days: getLeadTime(item.item_sku),
          estimated_delivery: getEstimatedDelivery(item.item_sku)
        }))

      const payload = {
        budget: budget.value,
        items: selectedItems
      }

      try {
        await api.createRestockingOrder(payload)
        successMessage.value = t('restocking.orderPlaced')
        selectedSkus.value = new Set()

        if (successTimer) clearTimeout(successTimer)
        successTimer = setTimeout(() => {
          successMessage.value = null
        }, 4000)
      } catch (err) {
        error.value = 'Failed to place restocking order: ' + err.message
      }
    }

    const loadData = async () => {
      try {
        loading.value = true
        error.value = null
        forecastItems.value = await api.getDemandForecastsWithCosts()
      } catch (err) {
        error.value = 'Failed to load demand forecasts: ' + err.message
      } finally {
        loading.value = false
      }
    }

    onMounted(loadData)

    return {
      t,
      loading,
      error,
      budget,
      selectedSkus,
      recommendedItems,
      totalSelectedCost,
      remainingBudget,
      successMessage,
      toggleSelection,
      getTrendBadgeClass,
      getLeadTime,
      getEstimatedDelivery,
      placeOrder
    }
  }
}
</script>

<style scoped>
/* Budget Card */
.budget-card .card-header {
  align-items: baseline;
}

.budget-amount {
  font-size: 1.75rem;
  font-weight: 700;
  color: #2563eb;
  letter-spacing: -0.025em;
}

.card-description {
  font-size: 0.875rem;
  color: #64748b;
  margin-top: 0.25rem;
  font-weight: 400;
}

/* Slider */
.budget-controls {
  margin-bottom: 1rem;
}

.budget-slider {
  width: 100%;
  height: 6px;
  -webkit-appearance: none;
  appearance: none;
  background: #e2e8f0;
  border-radius: 3px;
  outline: none;
  cursor: pointer;
  accent-color: #2563eb;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
}

.budget-slider::-moz-range-thumb {
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: none;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.4);
}

.budget-range-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: #94a3b8;
  margin-top: 0.375rem;
}

/* Budget bar */
.budget-bar-container {
  height: 10px;
  background: #e2e8f0;
  border-radius: 5px;
  overflow: hidden;
  margin-bottom: 1.25rem;
}

.budget-bar-fill {
  height: 100%;
  background: #2563eb;
  border-radius: 5px;
  transition: width 0.3s ease, background 0.3s ease;
}

.budget-bar-fill.over-budget {
  background: #ef4444;
}

/* Budget stats row */
.budget-stats {
  display: flex;
  gap: 1.5rem;
  flex-wrap: wrap;
}

.budget-stat {
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 0.75rem 1.25rem;
  min-width: 150px;
}

.budget-stat-label {
  font-size: 0.75rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: 0.375rem;
}

.budget-stat-value {
  font-size: 1.25rem;
  font-weight: 700;
  color: #0f172a;
}

.budget-stat-value.over-budget-text {
  color: #ef4444;
}

/* Table */
.restocking-table {
  table-layout: fixed;
  width: 100%;
}

.col-check {
  width: 36px;
}

.col-sku {
  width: 100px;
}

.col-name {
  width: 200px;
}

.col-trend {
  width: 110px;
}

.col-num {
  width: 110px;
}

.col-lead {
  width: 90px;
}

.col-delivery {
  width: 110px;
}

/* Dimmed rows for over-budget items */
.dimmed-row {
  opacity: 0.45;
}

.over-budget-note {
  font-style: italic;
  color: #ef4444;
  font-size: 0.813rem;
}

.no-items {
  padding: 2rem;
  text-align: center;
  color: #64748b;
  font-size: 0.938rem;
}

/* Order actions */
.order-actions {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-top: 1.25rem;
  padding-top: 1.25rem;
  border-top: 1px solid #e2e8f0;
}

.place-order-btn {
  background: #2563eb;
  color: white;
  border: none;
  padding: 0.75rem 1.75rem;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn.btn-disabled,
.place-order-btn:disabled {
  background: #cbd5e1;
  color: #94a3b8;
  cursor: not-allowed;
}

.order-warning {
  font-size: 0.875rem;
  color: #ef4444;
}

/* Success banner */
.success-banner {
  background: #059669;
  color: white;
  padding: 0.875rem 1.25rem;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 500;
  margin-bottom: 1.25rem;
}
</style>
