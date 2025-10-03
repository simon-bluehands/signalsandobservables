<template>
  <div style="display: flex; gap: 24px;">
    <!-- Basket Header -->
    <div class="flex items-center gap-2 mb-6">
      <i class="fas fa-shopping-basket text-2xl text-green-600"></i>
      <h2 class="text-xl font-bold">Shopping Basket</h2>
    </div>

    <!-- Basket Items -->
    <div
      v-for="(item, index) in items"
      :key="index"
      class="flex flex-col gap-2 border-b pb-4 mb-4"
    >
      <div class="flex justify-between items-center">
        <div class="flex items-center gap-2">
          <i class="fas fa-box text-gray-500"></i>
          <span class="font-medium">{{ item.name + ` (${cart.filter(i => i.name === item.name).length})` }}</span>
        </div>
        <div style="color: white;">
          ${{ item.price }}
        </div>
        <div style="display: flex; gap: 10px; flex-direction: row; cursor: pointer;">
          <div @click="addItem(item)" style="border: 1px solid gray; padding: 5px; border-radius: 5px;">
            {{ '+' }}
          </div>
          <div v-if="cart.find(i => i.name === item.name)" @click="removeItem(item)" style="border: 1px solid gray; padding: 5px; border-radius: 5px;">
            {{ '-' }}
          </div>
          </div>
      </div>
    </div>

     <div class="border rounded p-4 mt-4">
      <h3 class="text-lg font-bold mb-3">Discount Codes</h3>
      
      <!-- Add new discount code -->
      <div class="flex gap-2 mb-4">
        <input 
          v-model="newCode"
          type="text"
          placeholder="Code"
          class="border rounded px-2 py-1"
        />
        <input 
          v-model="newDiscount"
          type="number"
          placeholder="Discount (0-1)"
          class="border rounded px-2 py-1 w-32"
        />
        <button 
          @click="addDiscountCode"
          class="bg-green-600 text-white px-4 py-1 rounded"
        >
          Add
        </button>
      </div>

      <!-- Available discount codes -->
      <div class="space-y-2">
        <div v-for="discount in discountCodes" :key="discount.code" 
             class="flex justify-between items-center border-b pb-2">
          <span>{{ discount.code }} ({{ discount.value * 100 }}%)</span>
          <div class="flex gap-2">
            <button 
              @click="applyDiscountCode(discount.code)"
              :class="{'bg-green-600': currentDiscountCode === discount.code}"
              class="px-3 py-1 rounded text-white bg-gray-600"
            >
              Apply
            </button>
            <button 
              @click="removeDiscountCode(discount.code)"
              class="px-3 py-1 rounded text-white bg-red-600"
            >
              Remove
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Total -->
    <div class="flex justify-between items-center mt-6">
      <span class="text-lg font-bold">Total:</span>
      <span class="text-xl font-extrabold text-green-600">
        ${{ totalPrice + ` (incl. taxes: $${taxes})` }}
      </span>
       <span v-if="ageCheckRequired" class="text-xl font-extrabold text-green-600">
        ${{ '  Age Check required' }}
      </span>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue';


type Item = {
  name: string;
  price: number;
};

const newCode = ref('');
const newDiscount = ref(0);
const discountCodes = ref<{code: string, value: number}[]>([]);

const addDiscountCode = () => {
  if (newCode.value && newDiscount.value > 0 && newDiscount.value <= 1) {
    discountCodes.value.push({ code: newCode.value, value: newDiscount.value });
    newCode.value = '';
    newDiscount.value = 0;
  }
};

const removeDiscountCode = (code: string) => {
  const updatedCodes = discountCodes.value.filter(d => d.code !== code);
  discountCodes.value = updatedCodes;
};

// Sample basket items
const items: Item[] = [
  {
    name: "Apple",
    price: 3,
  },
  {
    name: "Laptop",
    price: 1200,
  },
  {
    name: "Shoes",
    price: 80,
  },
  {
    name: "Whiskey",
    price: 150,
  },
];

const currentDiscountCode = ref<string | null>(null);

const applyDiscountCode = (code: string) => {
  if (discountCodes.value.find(d => d.code === code)) {
    currentDiscountCode.value = code;
  }
};

const cart = ref<Item[]>([]);

const addItem = (item: Item) => {
  cart.value.push(item);
};

const removeItem = (item: Item) => {
  const index = cart.value.findIndex(i => i.name === item.name);
  if (index !== -1) {
    cart.value.splice(index, 1);
  }
};


const totalPrice = computed(() => {
   const totalPrice = cart.value.reduce((sum, item) => sum + item.price, 0)
   if(currentDiscountCode.value) {
    const discount = discountCodes.value.find(d => d.code === currentDiscountCode.value);
    if (discount) {
      return Math.round((totalPrice * (1 - discount.value)) * 100) / 100;
    }
  }
  return totalPrice;
});

const ageCheckRequired = computed(() =>
  cart.value.some(item => item.name === "Whiskey")
);

const taxes = computed(() =>
  Math.round(totalPrice.value * 0.19 * 100) / 100
);

</script>

<style scoped>
/* Optional hover effect for basket */
</style>
