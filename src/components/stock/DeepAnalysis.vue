<template>
  <q-card class="bg-grey-10 text-white rounded-borders shadow-2 overflow-hidden" flat bordered>
    <q-card-section class="bg-blue-grey-10 row items-center q-pb-none">
      <div class="text-subtitle1 text-weight-bold text-blue-3">
        <q-icon name="query_stats" class="q-mr-sm" />
        DEEP FUNDAMENTAL AUDIT
      </div>
      <q-space />
      <q-btn flat round dense icon="refresh" :loading="loading" @click="analyzeFinancials(true)" />
    </q-card-section>

    <q-card-section class="q-pa-md">
      <div v-if="loading" class="column items-center justify-center q-pa-xl">
        <q-spinner-ios color="blue-4" size="40px" />
        <div class="q-mt-md text-caption text-grey-5 text-uppercase tracking-widest">
          Parsing Historical Data...
        </div>
      </div>

      <div v-else class="analysis-container">
        <div class="text-body2 text-grey-3 line-height-relaxed" v-html="formattedAnalysis"></div>

        <div class="q-mt-md row items-center justify-between bg-grey-9 q-pa-sm rounded-borders">
          <span class="text-caption text-grey-5">Data Points Analyzed:</span>
          <q-badge color="blue-7" label="YoY Trend Found" />
        </div>
      </div>
    </q-card-section>
  </q-card>
</template>

<script>
import { GoogleGenerativeAI } from '@google/generative-ai'

export default {
  name: 'DeepAnalysis',

  props: {
    stockFinancialData: {
      type: Array,
      required: true,
      default: () => [],
    },
  },

  data() {
    return {
      aiResult: '',
      loading: false,
    }
  },

  computed: {
    formattedAnalysis() {
      if (!this.aiResult) return 'No data available for analysis.'
      return this.aiResult
        .replace(/\*\*(.*?)\*\*/g, '<b class="text-blue-2">$1</b>')
        .replace(/\n/g, '<br>')
    },
  },

  watch: {
    stockFinancialData: {
      handler(newVal) {
        if (newVal && newVal.length > 0) {
          // Calling without 'true' means it will check the cache first
          this.analyzeFinancials()
        }
      },
      immediate: true,
    },
  },

  methods: {
    // Added a forceRefresh parameter defaulting to false
    async analyzeFinancials(forceRefresh = false) {
      if (!this.stockFinancialData?.length) return

      // NOTE: If you plan to analyze multiple stocks, consider making this key dynamic
      // Example: `deep_analysis_${this.stockFinancialData[0].FiscalYear}`
      const cacheKey = 'deep_analysis'

      // 1. Check LocalStorage first
      if (!forceRefresh) {
        const savedData = localStorage.getItem(cacheKey)
        if (savedData) {
          try {
            this.aiResult = JSON.parse(savedData)
            console.log('Loaded analysis from cache.')
            return // Exit early to prevent API call
          } catch (e) {
            console.warn('Failed to parse cached analysis. Fetching new data.', e)
          }
        }
      }

      // 2. If no cache or forceRefresh is true, call Gemini
      const apiKey = import.meta.env.VITE_GEMINI_KEY
      if (!apiKey) return

      this.loading = true

      try {
        console.log('Calling Gemini API...')
        const genAI = new GoogleGenerativeAI(apiKey)
        const model = genAI.getGenerativeModel({ model: 'gemini-2.5-flash' })

        const summary = this.stockFinancialData.map((y) => ({
          year: y.FiscalYear,
          netIncome: y.stockFinancialMap?.INC?.find((i) => i.displayName?.includes('Net Income'))
            ?.value,
          assets: y.stockFinancialMap?.BAL?.find((i) => i.displayName?.includes('Total Assets'))
            ?.value,
        }))

        const prompt = `Analyze this financial history: ${JSON.stringify(summary)}. Identify growth trends.`

        const result = await model.generateContent(prompt)
        const textResponse = result.response.text()

        // Save successful result to cache
        localStorage.setItem(cacheKey, JSON.stringify(textResponse))
        this.aiResult = textResponse
      } catch (error) {
        console.error('Gemini Error:', error)
        if (error.message.includes('404')) {
          this.aiResult = 'Model Error: 1.5-Flash has been retired. Please use gemini-2.5-flash.'
        } else {
          this.aiResult = 'Analysis unavailable at the moment.'
        }
      } finally {
        this.loading = false
      }
    },
  },
}
</script>

<style scoped>
.rounded-borders {
  border-radius: 16px;
}
.line-height-relaxed {
  line-height: 1.7;
}
.tracking-widest {
  letter-spacing: 0.1em;
}
.analysis-container {
  animation: fadeIn 0.5s ease-in-out;
}
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(5px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
