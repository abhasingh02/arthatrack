<template>
  <q-card class="bento-cell bg-grey-10 q-pa-md shadow-0">
    <div class="text-subtitle1 text-weight-bold text-primary q-mb-md">Key Metrics</div>
    <div class="row q-col-gutter-sm">
      <div v-for="metric in displayMetrics" :key="metric.key" class="col-6 col-md-4">
        <div class="bg-black q-pa-sm rounded-borders" style="border: 1px solid #333">
          <div class="text-caption text-grey-5 ellipsis" :title="metric.displayName">
            {{ metric.displayName }}
          </div>
          <div class="text-subtitle2 text-weight-bold">{{ metric.value }}</div>
        </div>
      </div>
    </div>
  </q-card>
</template>

<script>
export default {
  props: {
    metrics: { type: Array, required: true },
  },
  computed: {
    displayMetrics() {
      // Pick the top 9 most important metrics so the UI doesn't clutter
      const keysToKeep = [
        'marketCap',
        '52WeekHigh',
        '52WeekLow',
        'beta',
        'avgTradingVolumeLast10Days',
        'price1DayPercentChange',
        'priceYTDPricePercentChange',
      ]
      return this.metrics.filter((m) => keysToKeep.includes(m.key))
    },
  },
}
</script>
