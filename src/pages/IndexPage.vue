<template>
  <q-page class="bg-black text-white flex flex-center q-pa-md">
    <q-card class="bento-container shadow-24">
      <q-card-section>
        <div class="row items-center q-mb-xl">
          <q-icon name="analytics" color="primary" size="lg" class="q-mr-md" />
          <div class="text-h4 text-weight-bolder tracking-tighter">ArthaTrack</div>
        </div>

        <q-select
          v-model="selectedStock"
          use-input
          hide-selected
          fill-input
          input-debounce="400"
          label="Search Company (e.g. Tata, HDFC)"
          :options="options"
          @filter="filterFn"
          @update:model-value="onStockSelect"
          dark
          outlined
          color="primary"
          class="q-mb-md"
        >
          <template v-slot:option="scope">
            <q-item v-bind="scope.itemProps">
              <q-item-section>
                <q-item-label class="text-weight-bold">{{ scope.opt.label }}</q-item-label>
                <q-item-label caption class="text-grey-5">{{ scope.opt.industry }}</q-item-label>
              </q-item-section>
              <q-item-section side>
                <q-badge color="grey-9" text-color="primary" :label="scope.opt.symbol" />
              </q-item-section>
            </q-item>
          </template>

          <template v-slot:no-option>
            <q-item>
              <q-item-section class="text-grey">
                {{ searchTerm.length < 3 ? 'Type 3+ characters...' : 'No companies found' }}
              </q-item-section>
            </q-item>
          </template>
        </q-select>

        <div v-if="details" class="q-mt-xl animate-fade">
          <div class="row justify-between items-end q-mb-lg">
            <div>
              <div class="text-overline text-primary">{{ details.sector }}</div>
              <div class="text-h4 text-weight-bold">{{ details.name }}</div>
            </div>
            <div class="text-right">
              <div class="text-h3 text-weight-light">₹{{ details.price }}</div>
              <q-badge :color="details.pChange >= 0 ? 'positive' : 'negative'" class="q-pa-xs">
                {{ details.pChange >= 0 ? '▲' : '▼' }} {{ details.pChange }}%
              </q-badge>
            </div>
          </div>

          <div class="row q-col-gutter-md">
            <div class="col-12">
              <div class="bento-cell bg-grey-10 q-pa-md">
                <div class="text-caption text-grey">Market Sentiment</div>
                <div class="text-h6" :class="getTrendColor(details.overallTrend)">
                  {{ details.overallTrend }}
                </div>
              </div>
            </div>
            <div class="col-6">
              <div class="bento-cell bg-grey-10 q-pa-md">
                <div class="text-caption text-grey">Short Term</div>
                <div class="text-subtitle1">{{ details.shortTrend }}</div>
              </div>
            </div>
            <div class="col-6">
              <div class="bento-cell bg-grey-10 q-pa-md">
                <div class="text-caption text-grey">Long Term</div>
                <div class="text-subtitle1">{{ details.longTrend }}</div>
              </div>
            </div>
          </div>
        </div>
      </q-card-section>

      <q-card-section class="text-center">
        <div class="text-caption text-grey-8">Powered by JB NeoTech</div>
      </q-card-section>
    </q-card>
  </q-page>
</template>

<script>
import axios from 'axios'

export default {
  data() {
    return {
      selectedStock: null,
      searchTerm: '',
      options: [],
      details: null,
      apiKey: import.meta.env.VITE_API_KEY,
      url: import.meta.env.VITE_URL,
    }
  },
  methods: {
    async filterFn(val, update, abort) {
      this.searchTerm = val
      if (val.length < 3) {
        abort()
        return
      }

      try {
        const res = await axios.get(`${this.url}/industry_search`, {
          params: { query: val },
          headers: {
            'x-api-key': this.apiKey, // This fixes the "Missing API Key" from your screenshot
          },
        })
        console.log('res', res)

        update(() => {
          this.options = res.data.map((item) => ({
            label: item.commonName,
            value: item.exchangeCodeNsi,
            symbol: item.exchangeCodeNsi,
            industry: item.mgIndustry,
            sector: item.mgSector,
            trend: item.activeStockTrends,
          }))
        })
      } catch (err) {
        console.log(err)

        abort()
      }
    },

    async onStockSelect(target) {
      console.log('target', target)

      if (!target) return
      this.$q.loading.show({ message: 'Syncing Market Data...' })

      try {
        // FIX: Only pass the symbol/value string, not the whole 'target' object
        const res = await axios.get(`${this.url}/stock`, {
          params: { symbol: target.value, name: target.value }, // Use .value (which is the symbol)
          headers: { 'x-api-key': this.apiKey },
        })

        // Handle the array response (API usually returns an array for /stock)
        const stockData = Array.isArray(res.data) ? res.data[0] : res.data
        console.log('stockData', stockData)

        this.details = {
          name: target.label,
          sector: target.sector,
          price: stockData.currentPrice || 'N/A',
          pChange: stockData.percentChange || 0,
          overallTrend: target.trend?.overallRating || 'Neutral',
          shortTrend: target.trend?.shortTermTrends || 'N/A',
          longTrend: target.trend?.longTermTrends || 'N/A',
        }
      } catch (err) {
        console.error(err)
        this.$q.notify({ message: 'Price Fetch Failed', color: 'negative' })
      } finally {
        this.$q.loading.hide()
      }
    },

    getTrendColor(trend) {
      if (trend?.includes('Bullish')) return 'text-positive'
      if (trend?.includes('Bearish')) return 'text-negative'
      return 'text-white'
    },
  },
}
</script>

<style lang="scss" scoped>
.bento-container {
  width: 100%;
  max-width: 550px;
  background: #0a0a0a;
  border-radius: 40px;
  border: 1px solid #1a1a1a;
}
.bento-cell {
  border-radius: 24px;
  border: 1px solid #222;
  transition: transform 0.2s ease;
  &:hover {
    transform: scale(1.02);
  }
}
.tracking-tighter {
  letter-spacing: -2px;
}
.animate-fade {
  animation: slideUp 0.6s cubic-bezier(0.23, 1, 0.32, 1);
}
@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
