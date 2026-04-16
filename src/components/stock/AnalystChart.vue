<template>
  <q-card class="bento-cell bg-grey-10 q-pa-md">
    <div class="text-subtitle1 text-grey-5 q-mb-md">Market Sentiment</div>
    <apexchart type="donut" height="250" :options="chartOptions" :series="series" />
  </q-card>
</template>

<script>
export default {
  props: ['ratings'],
  computed: {
    chartData() {
      return this.ratings.filter((r) => r.ratingName !== 'Total')
    },
    series() {
      return this.chartData.map((r) => parseInt(r.ratingValue))
    },
    chartOptions() {
      return {
        labels: this.chartData.map((r) => r.ratingName),
        legend: { position: 'bottom' },
        theme: { mode: 'dark' },
        colors: ['#2e7d32', '#4caf50', '#fbc02d', '#f44336', '#d32f2f'],
      }
    },
  },
}
</script>
