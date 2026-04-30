<template>
  <div>
    <h2>Список бронювань</h2>

    <ul>
      <li v-for="booking in bookings" :key="booking.id">
        {{ booking.name }} — {{ booking.offer }}
      </li>
    </ul>

  </div>
</template>

<script>
export default {
  name: "BookingList",

  props: {
    bookings: Array
  }
}
</script>