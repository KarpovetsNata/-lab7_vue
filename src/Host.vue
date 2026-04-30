<template>

<div class="container">

<h1>Relecloud Moon Travel 🚀</h1>

<p class="subtitle">
Ласкаво просимо до системи бронювання подорожей на Місяць
</p>


<div class="form-box">

<h2>Форма бронювання</h2>

<input
v-model="customerName"
placeholder="Введіть ваше ім'я"
/>

<select v-model="selectedOffer">

<option disabled value="">Оберіть тариф</option>

<option>Економ</option>
<option>Бізнес</option>
<option>VIP</option>

</select>

<button @click="confirmBooking">
Забронювати
</button>


<p v-if="bookingConfirmed" class="success">

Бронювання підтверджено:
{{ customerName }} ({{ selectedOffer }})

</p>

</div>


<div class="list-box">

<BookingList :bookings="bookings" />

</div>


</div>

</template>


<script>

import BookingList from "./BookingList.vue"

export default {

components: {
BookingList
},

data() {

return {

customerName: "",

selectedOffer: "",

bookingConfirmed: false,

bookings: [

{ id: 1, name: "Іван", offer: "VIP" },

{ id: 2, name: "Марія", offer: "Бізнес" },

{ id: 3, name: "Олег", offer: "Економ" }

]

}

},

methods: {

confirmBooking() {

if (this.customerName && this.selectedOffer) {

this.bookings.push({

id: Date.now(),

name: this.customerName,

offer: this.selectedOffer

})

this.bookingConfirmed = true

}

}

}

}

</script>


<style>

body {

margin: 0;

font-family: Segoe UI, sans-serif;

background: linear-gradient(135deg, #0f172a, #020617);

color: white;

}


.container {

text-align: center;

padding: 40px;

}


.subtitle {

opacity: 0.8;

margin-bottom: 30px;

}


.form-box {

background: #111827;

padding: 25px;

border-radius: 15px;

width: 350px;

margin: auto;

box-shadow: 0 0 20px rgba(0,0,0,0.6);

}


input, select {

width: 90%;

padding: 10px;

margin: 10px 0;

border-radius: 8px;

border: none;

outline: none;

font-size: 15px;

}


button {

background: linear-gradient(45deg, #6366f1, #22c55e);

color: white;

border: none;

padding: 12px 25px;

border-radius: 10px;

cursor: pointer;

font-size: 16px;

transition: 0.3s;

}


button:hover {

transform: scale(1.05);

}


.success {

margin-top: 15px;

color: #22c55e;

font-weight: bold;

}


.list-box {

margin-top: 30px;

background: #020617;

padding: 20px;

border-radius: 15px;

width: 350px;

margin-left: auto;

margin-right: auto;

box-shadow: 0 0 15px rgba(0,0,0,0.5);

}

</style>