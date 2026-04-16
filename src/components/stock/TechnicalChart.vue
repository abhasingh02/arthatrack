<template>
  <q-card class="bento-cell bg-grey-10 q-pa-md shadow-24">
    <div class="row items-center justify-between q-mb-md">
      <div class="row items-center">
        <q-icon name="show_chart" color="primary" size="md" class="q-mr-sm" />
        <div class="text-h6 text-weight-bolder tracking-tighter">Technical Pulse</div>
      </div>
      <div class="row q-gutter-sm">
        <q-badge outline color="primary" label="BSE" />
        <q-badge outline color="accent" label="NSE" />
        <q-badge outline color="orange" label="52W Low" />
      </div>
    </div>

    <div v-if="hasData" class="animate-fade">
      <apexchart
        ref="techChart"
        type="line"
        height="350"
        :options="chartOptions"
        :series="series"
      />
    </div>

    <div v-else class="flex flex-center text-grey-8" style="height: 350px">
      <q-spinner-dots size="2em" />
    </div>
  </q-card>
</template>

<script>
export default {
  props: {
    // Expected path from your JSON: stockTechnicalData
    technicalData: {
      type: Array,
      required: true,
      default: () => [],
    },
  },
  computed: {
    hasData() {
      return this.technicalData && this.technicalData.length > 0
    },

    // Mapping the JSON array to a three-part chart series
    series() {
      if (!this.hasData) return []

      return [
        {
          name: 'BSE (INR)',
          type: 'area', // Area gives it that subtle trading background feel
          data: this.technicalData.map((d) => parseFloat(d.bsePrice)),
        },
        {
          name: 'NSE (INR)',
          type: 'line', // Crisp line for the primary market
          data: this.technicalData.map((d) => parseFloat(d.nsePrice)),
        },
        {
          name: '% Change',
          type: 'line', // Percentage mapped to the separate Y-axis
          data: this.technicalData.map((d) => parseFloat(d.percentChange)),
        },
      ]
    },

    chartOptions() {
      if (!this.hasData) return {}

      return {
        chart: {
          id: 'bento-stock-pulse',
          theme: 'dark',
          background: 'transparent',
          foreColor: '#a1a1aa',
          toolbar: { show: false }, // Keeping it clean for the bento look
        },
        colors: ['#00FFC2', '#635BFF', '#fbc02d'], // carbon mint, accent, and percentage orange
        stroke: { curve: 'smooth', width: [1, 3, 2] }, // thinnest area, boldest primary NSE, bold percentage
        fill: {
          type: ['gradient', 'solid', 'solid'],
          gradient: { shadeIntensity: 1, opacityFrom: 0.3, opacityTo: 0.05 },
        },
        markers: { size: 0, hover: { size: 5 } },

        // Define Categories using the "Days" key
        xaxis: {
          categories: this.technicalData.map((d) => `${d.days}D`),
          tooltip: { enabled: false },
          axisBorder: { show: false },
          axisTicks: { show: false },
          grid: { borderColor: '#222' },
        },

        // --- KEY FEATURE: Dual Y-Axes ---
        // Axis 0 & 1: Mapping to PRICE series (BSE & NSE)
        yaxis: [
          {
            seriesName: 'NSE (INR)',
            show: true,
            title: { text: 'Market Price (₹)', style: { color: '#635BFF' } },
            labels: {
              formatter: (val) => val?.toFixed(2),
              style: { colors: ['#635BFF'] },
            },
            axisBorder: { show: true, color: '#635BFF' },
          },
          {
            seriesName: 'BSE (INR)',
            show: false, // Hidden but needed for the dual axis structure
          },

          // Axis 2: Mapping to PERCENTAGE CHANGE series
          {
            opposite: true, // Maps to the right side like the reference chart
            seriesName: '% Change',
            show: true,
            title: { text: 'Pulse Change %', style: { color: '#fbc02d' } },
            labels: {
              formatter: (val) => `${val?.toFixed(2)}%`,
              style: { colors: ['#fbc02d'] },
            },
            axisBorder: { show: true, color: '#fbc02d' },
            grid: { show: true, borderColor: '#333', strokeDashArray: 3 },
          },
        ],

        // Customize the hover tooltip to show all values in dark mode
        tooltip: {
          theme: 'dark',
          shared: true,
          intersect: false,
          y: {
            formatter: (val, { seriesIndex }) => {
              if (seriesIndex === 2) return `${val.toFixed(2)}%` // Formatting percentage tooltip
              return `₹${val.toFixed(2)}` // Formatting price tooltip
            },
          },
        },
      }
    },
  },
}
</script>

<style lang="scss" scoped>
.bento-cell {
  border-radius: 24px;
  border: 1px solid #222;
  transition:
    transform 0.2s ease,
    border-color 0.2s ease;
  &:hover {
    transform: translateY(-2px);
    border-color: #333;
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
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
