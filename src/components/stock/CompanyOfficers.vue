<template>
  <q-card class="bento-cell bg-grey-10 q-pa-md shadow-0">
    <div class="text-subtitle1 text-weight-bold text-primary q-mb-md">Leadership Team</div>

    <q-scroll-area style="height: 250px">
      <q-list dark separator class="bg-transparent">
        <q-item v-for="(officer, index) in officersList" :key="index" class="q-px-none">
          <q-item-section>
            <q-item-label class="text-weight-bold">
              {{ officer.firstName }} {{ officer.mI ? officer.mI + ' ' : '' }}{{ officer.lastName }}
            </q-item-label>
            <q-item-label caption class="text-grey-5" lines="2">
              {{ officer.title.Value }}
            </q-item-label>
          </q-item-section>

          <q-item-section side top>
            <q-badge color="grey-8" text-color="white" class="q-mt-xs">
              Age: {{ officer.age && officer.age !== 'NA' ? officer.age : 'N/A' }}
            </q-badge>
          </q-item-section>
        </q-item>
      </q-list>
    </q-scroll-area>
  </q-card>
</template>

<script>
export default {
  props: {
    // We expect the 'officers' object from the JSON
    officersData: {
      type: Object,
      required: true,
    },
  },
  computed: {
    officersList() {
      // Safely extract the array of officers
      return this.officersData?.officer || []
    },
  },
}
</script>

<style scoped>
.bento-cell {
  border-radius: 24px;
  border: 1px solid #222;
  height: 100%;
}
</style>
