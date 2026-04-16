<template>
  <q-card class="bg-grey-10 text-white" style="width: 700px; border-radius: 20px">
    <q-card-section class="scroll" style="max-height: 70vh">
      <q-list separator dark>
        <q-item v-for="news in newsList" :key="news.id" class="q-py-md">
          <q-item-section avatar top v-if="news.listimage">
            <q-img :src="news.listimage" style="width: 80px; height: 80px; border-radius: 12px" />
          </q-item-section>

          <q-item-section>
            <q-item-label class="text-weight-bold text-subtitle1 line-clamp-2">
              {{ news.headline }}
            </q-item-label>
            <q-item-label caption class="text-grey-5 q-mt-xs">
              <span v-html="news.summary"></span>
            </q-item-label>
            <div class="row items-center q-mt-sm q-gutter-x-md">
              <div class="text-caption text-primary">
                <q-icon name="schedule" size="14px" /> {{ formatTime(news.date) }}
              </div>
              <div class="text-caption text-grey-6">{{ news.timeToRead }} min read</div>
            </div>
          </q-item-section>

          <q-item-section side>
            <q-btn flat round icon="open_in_new" color="grey-7" @click="openNews(news.url)" />
          </q-item-section>
        </q-item>
      </q-list>
    </q-card-section>
  </q-card>
</template>

<script>
export default {
  props: {
    newsList: { type: Array, default: () => [] },
  },
  methods: {
    formatTime(dateStr) {
      const date = new Date(dateStr)
      return date.toLocaleDateString('en-IN', { day: 'numeric', month: 'short' })
    },
    openNews(path) {
      window.open(`https://www.livemint.com${path}`, '_blank')
    },
  },
}
</script>

<style scoped>
.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
</style>
