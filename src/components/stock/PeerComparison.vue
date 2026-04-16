<template>
  <q-card class="bento-cell bg-grey-10 q-pa-md shadow-0 rounded-borders">
    <div class="row items-center justify-between q-mb-md">
      <div class="text-subtitle1 text-weight-bold text-primary">Peer Comparison</div>
    </div>

    <q-table
      :rows="peers"
      :columns="columns"
      row-key="tickerId"
      :pagination="pagination"
      dark
      flat
      bordered
      class="bg-transparent peer-table"
    >
      <template v-slot:body-cell-company="props">
        <q-td :props="props">
          <div class="row items-center no-wrap">
            <q-avatar size="32px" class="q-mr-sm bg-white">
              <img :src="props.row.imageUrl" />
            </q-avatar>
            <div class="column">
              <div class="text-weight-bold">{{ props.row.companyName }}</div>
              <div class="text-caption text-grey-6">{{ props.row.languageSupport }}</div>
            </div>
          </div>
        </q-td>
      </template>

      <template v-slot:body-cell-price="props">
        <q-td :props="props">
          <div class="text-weight-bold">₹{{ props.row.price }}</div>
          <div
            :class="props.row.percentChange >= 0 ? 'text-positive' : 'text-negative'"
            class="text-caption"
          >
            {{ props.row.percentChange >= 0 ? '▲' : '▼' }} {{ Math.abs(props.row.percentChange) }}%
          </div>
          <div class="text-caption text-grey-5">
            ₹{{ (props.row.marketCap / 100000).toFixed(2) }}L Cr
          </div>
        </q-td>
      </template>

      <template v-slot:body-cell-valuation="props">
        <q-td :props="props">
          <div>
            {{ props.row.priceToEarningsValueRatio }} <span class="text-grey-7">/</span>
            {{ props.row.priceToBookValueRatio }}
          </div>
          <div class="text-caption text-grey-7">P/E | P/B</div>
        </q-td>
      </template>

      <template v-slot:body-cell-rating="props">
        <q-td :props="props">
          <q-badge :color="getRatingBg(props.row.overallRating)" outline>
            {{ props.row.overallRating }}
          </q-badge>
        </q-td>
      </template>

      <template v-slot:body-cell-details="props">
        <q-td :props="props" class="text-center">
          <q-icon name="info" color="blue-grey-4" size="20px" class="cursor-pointer">
            <q-tooltip
              class="bg-blue-grey-10 text-white shadow-4"
              anchor="top middle"
              self="bottom middle"
            >
              <div class="q-pa-xs" style="min-width: 220px">
                <div class="text-weight-bold text-blue-4 q-mb-sm border-bottom">
                  {{ props.row.companyName }} Details
                </div>

                <div class="row q-col-gutter-sm">
                  <div class="col-6">
                    <div class="text-caption text-grey-5">52W Range</div>
                    <div class="text-caption">H: {{ props.row.yhigh }}</div>
                    <div class="text-caption">L: {{ props.row.ylow }}</div>
                  </div>
                  <div class="col-6">
                    <div class="text-caption text-grey-5">ROE (TTM)</div>
                    <div class="text-caption">
                      {{ props.row.returnOnAverageEquityTrailing12Month }}%
                    </div>
                    <div class="text-caption text-grey-6">
                      5Y: {{ props.row.returnOnAverageEquity5YearAverage }}%
                    </div>
                  </div>
                  <div class="col-6">
                    <div class="text-caption text-grey-5">Net Margin</div>
                    <div class="text-caption">
                      {{ props.row.netProfitMarginPercentTrailing12Month }}%
                    </div>
                  </div>
                  <div class="col-6">
                    <div class="text-caption text-grey-5">Debt/Equity</div>
                    <div class="text-caption">
                      {{ props.row.ltDebtPerEquityMostRecentFiscalYear }}
                    </div>
                  </div>
                </div>
              </div>
            </q-tooltip>
          </q-icon>
        </q-td>
      </template>
    </q-table>
  </q-card>
</template>

<script>
export default {
  name: 'PeerComparison',
  props: {
    peers: { type: Array, required: true },
  },
  data() {
    return {
      pagination: {
        rowsPerPage: 10,
        sortBy: 'marketCap',
        descending: true,
      },
      columns: [
        {
          name: 'company',
          label: 'Bank Name',
          align: 'left',
          field: 'companyName',
          sortable: true,
        },
        { name: 'price', label: 'Market Price', align: 'right', field: 'price', sortable: true },
        {
          name: 'valuation',
          label: 'Valuation',
          align: 'right',
          field: 'priceToEarningsValueRatio',
          sortable: true,
        },
        {
          name: 'rating',
          label: 'Sentiment',
          align: 'right',
          field: 'overallRating',
          sortable: true,
        },
        { name: 'details', label: 'Deep Info', align: 'center' },
      ],
    }
  },
  methods: {
    getRatingBg(rating) {
      if (rating === 'Bullish') return 'positive'
      if (rating === 'Bearish') return 'negative'
      return 'grey-7'
    },
  },
}
</script>

<style scoped>
.peer-table :deep(.q-table__card) {
  background: transparent;
}
.border-bottom {
  border-bottom: 1px solid rgba(255, 255, 255, 0.2);
  padding-bottom: 4px;
}
</style>
