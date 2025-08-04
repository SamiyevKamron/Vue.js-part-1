<template>
  <section class="bg-gray-300 py-8">
    <div class="max-w-[1360px] rounded-[10px] mx-auto bg-white p-4">
      <div class="grid grid-cols-3 gap-4">
        <div class="col-span-2 space-y-4">
          <div v-for="(cards, index) in cards" :key="index" class="p-4 rounded-xl bg-gray-100 flex gap-4">
            <img :src="cards.image" class="w-40 h-40 object-contain" />

            <div class="flex-1  flex flex-col justify-between">
              <h3 class="text-[#666666] mb-2 text-[13px] ml-[90px]">{{ cards.sum}}</h3>
              <h3 class="font-bold mb-2  text-lg">{{ cards.title }}</h3>

              <p class="text-[#F1352B] text-[18px] font-semibold">
                ${{ (cards.price * cards.count).toFixed(2) }}
              </p>

              <div class="flex items-center gap-2 mt-2">
                <div class="flex items-center border rounded-md overflow-hidden">
                  <button @click="changeCount(index, 'minus')" class="px-3 py-1">-</button>
                  <p class="px-4">{{ cards.count }}</p>
                  <button @click="changeCount(index, 'plus')" class="px-3 py-1">+</button>
                </div>
              </div>

              <div class="flex items-center gap-3 mt-4">
                <button class="bg-green-100 h-8 w-[200px] rounded text-green-500 font-medium">FREE SHIPPING</button>
                <button
                    v-if="cards.gift"
                    class="bg-red-100 h-8 w-[100px] rounded text-red-500 font-medium"
                >FREE GIFT</button>
              </div>

              <div class="flex gap-2">
                <img src="/src/assets/Symbol.svg" class="mt-2" alt="">
                <p class="text-black-800 mt-2">In stock</p>
              </div>
            </div>
          </div>
        </div>

       <div class="p-4 border border-[#1ABA1A] p-8 mt-[350px] rounded-xl shadow bg-white h-fit">
          <h2 class="text-lg font-bold mb-4">Order Summary</h2>
          <div class="flex justify-between mb-4">
            <p>Sub Total:</p>
            <p>${{ subtotal.toFixed(2) }}</p>
          </div>
          <div class="flex justify-between mb-4 border-t pt-2">
            <p>Shipping estimate:</p>
            <p>${{ shipping.toFixed(2) }}</p>
          </div>
          <div class="flex justify-between mb-4 border-t pt-2">
            <p>Tax estimate:</p>
            <p>${{ tax.toFixed(2) }}</p>
          </div>
          <div class="flex justify-between font-bold text-lg border-t pt-4 mb-4">
            <p>ORDER TOTAL:</p>
            <p>${{ total.toFixed(2) }}</p>
          </div>
          <button class="bg-[#1ABA1A] mt-4 text-white ml-[135px] w-[154px] h-[50px] rounded-[10px]">
            <p class="text-[12px]">CHECKOUT</p>
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { reactive, computed } from 'vue'

let cards = reactive([
  {
    sum: (152),
    title: 'SROK Smart Phone 128GB, Oled Retina',
    price: 579,
    count: 1,
    image: '/src/assets/prod26.png.svg',
    gift: false
  },
  {
    title: 'aPod Pro Tablet 2023 LTE + Wifi, GPS Cellular 12.9 Inch, 512GB',
    price: 979,
    count: 1,
    image: '/src/assets/prod27.png.svg',
    gift: false
  },
  {
    sum: (5),
    title: 'Samsung Galaxy X6 Ultra LTE 4G/128 Gb, Black Smartphone',
    price: 659,
    count: 1,
    image: '/src/assets/LinkThree.svg',
    gift: true,
  }
])

let changeCount = (index, action) => {
  if (action === 'plus') {
    cards[index].count++
  } else if (action === 'minus' && cards[index].count > 0) {
    cards[index].count--
  }
}

const subtotal = computed(() =>
    cards.reduce((sum, p) => sum + p.price * p.count, 0)
)

const shipping = computed(() => subtotal.value > 1000 ? 0 : 10)
const tax = computed(() => subtotal.value * 0.1)
const total = computed(() => subtotal.value + shipping.value + tax.value)
</script>