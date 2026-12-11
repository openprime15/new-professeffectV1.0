<template>
  <v-row>
    <v-col cols="12" sm="6" md="4">
      <v-menu
        ref="menu"
        v-model="menu"
        :close-on-content-click="false"
        transition="scale-transition"
        offset-y
        min-width="290px"
      >
        <template v-slot:activator="{ props }">
          <v-text-field
            v-model="selectDate"
            label="날짜를 선택해주세요"
            prepend-icon="event"
            readonly
            v-bind="props"
          ></v-text-field>
        </template>
        <v-date-picker v-model="date" :allowed-dates="allowedDates" hide-header multiple="range">
          <v-spacer></v-spacer>
          <v-btn variant="text" color="primary" @click="menu = false">Cancel</v-btn>
          <v-btn variant="text" color="primary" @click="menu = false">OK</v-btn>
        </v-date-picker>
      </v-menu>
    </v-col>
  </v-row>
</template>

<script>
export default {
  name: "DateTest",
  data() {
    return {
      date: [new Date()],
      menu: false,
      today: new Date().toISOString().substr(0, 10)
    };
  },
  methods: {
    allowedDates(val) {
      const day = val instanceof Date ? val.toISOString().substr(0, 10) : val;
      const start =
        this.date[0] instanceof Date
          ? this.date[0].toISOString().substr(0, 10)
          : this.date[0];
      return this.date[1] ? day >= this.today : day >= start;
    }
  },
  computed: {
    selectDate() {
      return this.date
        .map(d => (d instanceof Date ? d.toISOString().substr(0, 10) : d))
        .join("~");
    }
  }
};
</script>

<style>
</style>
