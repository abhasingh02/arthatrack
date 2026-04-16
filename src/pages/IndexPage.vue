<template>
  <q-page class="bg-dark text-white flex flex-center">
    <q-card class="bento-card bg-grey-10 q-pa-lg" style="width: 400px; border-radius: 24px">
      <div class="text-h5 text-weight-bold q-mb-md">ArthaTrack</div>

      <q-input
        v-model="stockInput"
        dark
        filled
        label="Enter Stock (e.g. HDFC)"
        @keyup.enter="fetchStock"
      >
        <template v-slot:append>
          <q-btn round flat icon="search" @click="fetchStock" :loading="loading" />
        </template>
      </q-input>

      <div v-if="stock" class="q-mt-xl animate-fade">
        <div class="row justify-between items-center">
          <div class="text-h6">{{ stock.name }}</div>
          <q-badge color="primary">{{ stock.symbol }}</q-badge>
        </div>

        <div class="text-h2 q-my-md">₹{{ stock.price }}</div>

        <div class="row q-col-gutter-sm">
          <div class="col-6">
            <div class="bg-grey-9 q-pa-md rounded-borders">
              <div class="text-caption text-grey">52W High</div>
              <div class="text-subtitle1">₹{{ stock.high }}</div>
            </div>
          </div>
          <div class="col-6">
            <div class="bg-grey-9 q-pa-md rounded-borders">
              <div class="text-caption text-grey">52W Low</div>
              <div class="text-subtitle1">₹{{ stock.low }}</div>
            </div>
          </div>
        </div>
      </div>
    </q-card>
  </q-page>
</template>

<script>
import axios from 'axios'

export default {
  data() {
    return {
      stockInput: '',
      loading: false,
      stock: null,
      apiKey: import.meta.env.VITE_API_KEY, // Get from indianapi.in or Zyla
    }
  },
  methods: {
    async fetchStock() {
      console.log('apiKey', this.apiKey)

      if (!this.stockInput) return
      this.loading = true
      try {
        // Step 1: Correction/Search
        const search = await axios.get(
          `https://indianapi.in/api/v1/search?name=${this.stockInput}`,
          {
            headers: { Authorization: `Bearer ${this.apiKey}` },
          },
        )

        if (search.data.stocks.length > 0) {
          const symbol = search.data.stocks[0].symbol

          // Step 2: Get Price details
          const details = await axios.get(`https://indianapi.in/api/v1/stock/${symbol}`, {
            headers: { Authorization: `Bearer ${this.apiKey}` },
          })

          this.stock = {
            name: details.data.companyName,
            symbol: details.data.symbol,
            price: details.data.lastPrice,
            high: details.data.high52,
            low: details.data.low52,
          }
        }
      } catch (err) {
        console.log('err', err)

        this.$q.notify({ message: 'Stock data unavailable', color: 'negative' })
      } finally {
        this.loading = false
      }
    },
  },
}
</script>
