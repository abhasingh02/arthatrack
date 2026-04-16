<template>
  <q-page class="bg-black text-white q-pa-md">
    <div class="max-width-container q-mx-auto">
      <div class="row items-center justify-between q-mb-lg">
        <div class="row items-center">
          <q-icon name="analytics" color="primary" size="lg" class="q-mr-sm" />
          <div class="text-h4 text-weight-bolder tracking-tighter">ArthaTrack</div>
        </div>
        <div class="col-12 col-md-4">
          <q-select
            v-model="selectedStock"
            use-input
            hide-selected
            fill-input
            label="Search Ticker (e.g. HDFCBANK)"
            :options="options"
            @filter="filterFn"
            @update:model-value="onStockSelect"
            dark
            outlined
            dense
            color="primary"
          />
        </div>
      </div>

      <div v-if="stockData" class="animate-fade">
        <div class="row items-end justify-between q-mb-md">
          <div>
            <div class="text-overline text-primary">{{ stockData.industry }}</div>
            <div class="text-h3 text-weight-bolder">{{ stockData.companyName }}</div>
          </div>
          <div class="text-right">
            <div class="text-h4">₹{{ stockData.stockDetailsReusableData.price }}</div>
            <q-badge :color="stockData.percentChange >= 0 ? 'positive' : 'negative'">
              {{ stockData.percentChange >= 0 ? '▲' : '▼' }} {{ stockData.percentChange }}%
            </q-badge>
          </div>
        </div>

        <q-tabs
          v-model="currentTab"
          dense
          class="text-grey-5 q-mb-lg"
          active-color="primary"
          indicator-color="primary"
          align="left"
          narrow-indicator
        >
          <q-tab name="overview" label="Overview" />
          <q-tab name="technicals" label="Technicals" />
          <q-tab name="leadership" label="Leadership" />
          <q-tab name="peers" label="Peers" />
          <q-tab name="news" label="News" />
          <q-tab name="deepanalysis" label="Deep Analysis" />
        </q-tabs>

        <q-tab-panels v-model="currentTab" animated class="bg-transparent">
          <q-tab-panel name="overview" class="q-pa-none">
            <div class="row q-col-gutter-md">
              <div class="col-12 col-md-8">
                <q-card class="bento-cell bg-grey-10 q-pa-md">
                  <div class="text-subtitle1 text-grey-5 q-mb-sm">About Company</div>

                  <div class="text-body1 text-weight-light">
                    {{ stockData.companyProfile.companyDescription }}
                  </div>
                  <div>
                    <span class="text-bold">mgIndustry:</span>
                    {{ stockData.companyProfile.mgIndustry }}
                  </div>
                  <div>
                    <span class="text-bold">ISIN:</span>
                    {{ stockData.companyProfile.isInId }}
                  </div>

                  <div class="row items-center q-gutter-sm">
                    <q-select v-model="selectedStock" style="min-width: 250px" />

                    <q-btn
                      v-if="stockData"
                      round
                      flat
                      color="grey-7"
                      icon="delete_sweep"
                      @click="clearStoredData"
                    >
                      <q-tooltip class="bg-red">Clear saved data</q-tooltip>
                    </q-btn>
                  </div>
                </q-card>
              </div>
              <div class="col-12 col-md-4">
                <AnalystChart :ratings="stockData.stockDetailsReusableData.stockAnalyst" />
              </div>
              <div class="col-12">
                <KeyMetrics :metrics="stockData.keyMetrics.priceandVolume" />
              </div>
            </div>
          </q-tab-panel>

          <q-tab-panel name="technicals" class="q-pa-none">
            <TechnicalChart :technicalData="stockData.stockTechnicalData" />
          </q-tab-panel>

          <q-tab-panel name="leadership" class="q-pa-none">
            <div class="row q-col-gutter-md">
              <div
                v-for="officer in stockData.companyProfile.officers.officer"
                :key="officer.rank"
                class="col-12 col-sm-6 col-md-4"
              >
                <q-card class="bento-cell bg-grey-10 q-pa-md">
                  <div class="text-weight-bold text-h6 text-primary">
                    {{ officer.firstName }} {{ officer.lastName }}
                  </div>
                  <div class="text-caption text-grey-4 q-mb-sm">{{ officer.title.Value }}</div>
                  <q-badge outline color="grey-7">Since: {{ officer.since }}</q-badge>
                </q-card>
              </div>
            </div>
          </q-tab-panel>

          <q-tab-panel name="peers" class="q-pa-none">
            <PeerComparison :peers="stockData.stockDetailsReusableData.peerCompanyList" />
          </q-tab-panel>
          <q-tab-panel name="news" class="q-pa-none">
            <NewsDialog :newsList="stockData.recentNews" />
          </q-tab-panel>
          <q-tab-panel name="deepanalysis" class="q-pa-none">
            <DeepAnalysis :stockFinancialData="stockData.stockFinancialData" />
          </q-tab-panel>
        </q-tab-panels>
      </div>

      <div v-else class="flex flex-center" style="height: 60vh">
        <div class="text-center text-grey-7">
          <q-icon name="insights" size="80px" />
          <div class="text-h5">Select a stock to view deep analytics</div>
        </div>
      </div>
    </div>
  </q-page>
</template>

<script>
import { ref } from 'vue'
import axios from 'axios'
import AnalystChart from 'components/stock/AnalystChart.vue'
import TechnicalChart from 'components/stock/TechnicalChart.vue'
import KeyMetrics from 'components/stock/KeyMetrics.vue'
import PeerComparison from 'components/stock/PeerComparison.vue'
import NewsDialog from 'src/components/stock/NewsDialog.vue'
import DeepAnalysis from 'src/components/stock/DeepAnalysis.vue'

export default {
  components: {
    AnalystChart,
    TechnicalChart,
    KeyMetrics,
    PeerComparison,
    NewsDialog,
    DeepAnalysis,
  },
  setup() {
    return {
      currentTab: ref('overview'),
      selectedStock: ref(null),
      stockData: ref(null),
      options: ref([]),
      url: process.env.VITE_URL,
      apiKey: process.env.VITE_API_KEY,
    }
  },
  mounted() {
    const savedData = localStorage.getItem('last_viewed_stock')
    if (savedData) {
      this.stockData = JSON.parse(savedData)
      this.selectedStock = {
        label: this.stockData.companyName,
        value: this.stockData.isInId,
      }
    }
  },
  methods: {
    async filterFn(val, update) {
      if (val.length < 3) return
      const res = await axios.get(`${this.url}/industry_search`, {
        params: { query: val },
        headers: { 'x-api-key': this.apiKey },
      })
      update(() => {
        this.options = res.data.map((i) => ({ label: i.commonName, value: i.exchangeCodeNsi }))
      })
    },
    async onStockSelect(target) {
      this.$q.loading.show()
      const res = await axios.get(`${this.url}/stock`, {
        params: { name: target.value },
        headers: { 'x-api-key': this.apiKey },
      })
      this.stockData = Array.isArray(res.data) ? res.data[0] : res.data
      localStorage.setItem('last_viewed_stock', JSON.stringify(this.stockData))
      this.$q.loading.hide()
    },
    // 3. Clear/Delete option
    clearStoredData() {
      this.$q
        .dialog({
          title: 'Delete Data',
          message: 'Are you sure you want to clear the saved stock details?',
          cancel: true,
          persistent: true,
          dark: true,
        })
        .onOk(() => {
          localStorage.removeItem('last_viewed_stock')
          localStorage.removeItem('deep_analysis')
          this.stockData = null
          this.selectedStock = null
          this.$q.notify({ message: 'Local data deleted', color: 'info', icon: 'delete' })
        })
    },
  },
}
</script>

<style scoped>
.max-width-container {
  max-width: 1300px;
}
.bento-cell {
  border-radius: 20px;
  border: 1px solid #333;
  height: 100%;
}
.animate-fade {
  animation: fadeIn 0.5s ease;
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
</style>
