<template>
  <q-card class="bento-cell bg-grey-10 q-pa-md shadow-0 h-100">
    <div class="text-subtitle1 text-weight-bold text-primary q-mb-md">Analyst Ratings</div>
    <apexchart type="donut" height="250" :options="chartOptions" :series="series" />
  </q-card>
</template>

<script>
export default {
  props: {
    ratings: { type: Array, required: true },
  },
  computed: {
    filteredRatings() {
      // Exclude the "Total" row from the pie chart
      return this.ratings.filter((r) => r.ratingName !== 'Total')
    },
    series() {
      return this.filteredRatings.map((r) => parseInt(r.ratingValue))
    },
    chartOptions() {
      return {
        chart: { foreColor: '#fff' },
        labels: this.filteredRatings.map((r) => r.ratingName),
        colors: ['#00E396', '#008FFB', '#FEB019', '#FF4560', '#775DD0'],
        theme: { mode: 'dark' },
        stroke: { show: true, colors: ['#121212'], width: 2 },
        dataLabels: { enabled: false },
        plotOptions: {
          pie: { donut: { size: '75%' } },
        },
      }
    },
  },
}
</script>
