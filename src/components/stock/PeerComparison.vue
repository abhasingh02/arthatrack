<template>
  <q-card class="bento-cell bg-grey-10 q-pa-md shadow-0">
    <div class="text-subtitle1 text-weight-bold text-primary q-mb-md">Peer Comparison</div>
    <q-markup-table dark flat class="bg-transparent">
      <thead>
        <tr>
          <th class="text-left">Price (₹)</th>
          <th class="text-right">Change</th>
          <th class="text-right">P/E Ratio</th>
          <th class="text-right">P/B Ratio</th>
          <th class="text-right">Rating</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(peer, index) in peers" :key="index">
          <td class="text-left text-weight-bold">{{ peer.price }}</td>
          <td
            :class="peer.percentChange >= 0 ? 'text-positive' : 'text-negative'"
            class="text-right"
          >
            {{ peer.percentChange >= 0 ? '+' : '' }}{{ peer.percentChange }}%
          </td>
          <td class="text-right">{{ peer.priceToEarningsValueRatio }}</td>
          <td class="text-right">{{ peer.priceToBookValueRatio }}</td>
          <td class="text-right" :class="getRatingColor(peer.overallRating)">
            {{ peer.overallRating }}
          </td>
        </tr>
      </tbody>
    </q-markup-table>
  </q-card>
</template>

<script>
export default {
  props: {
    peers: { type: Array, required: true },
  },
  methods: {
    getRatingColor(rating) {
      if (rating === 'Bullish' || rating === 'Strong Buy') return 'text-positive'
      if (rating === 'Bearish' || rating === 'Strong Sell') return 'text-negative'
      return 'text-white'
    },
  },
}
</script>
