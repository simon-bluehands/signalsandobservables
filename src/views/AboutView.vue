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
          <span class="font-medium">{{ item.name + ` (${$cart.value.filter(i => i.name === item.name).length})` }}</span>
        </div>
        <div style="color: white;">
          ${{ item.price }}
        </div>
        <div style="display: flex; gap: 10px; flex-direction: row; cursor: pointer;">
          <div @click="addItem(item)" style="border: 1px solid gray; padding: 5px; border-radius: 5px;">
            {{ '+' }}
          </div>
          <div v-if="$cart.value.find(i => i.name === item.name)" @click="removeItem(item)" style="border: 1px solid gray; padding: 5px; border-radius: 5px;">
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
        <div v-for="discount in $discountCodes.value" :key="discount.code" 
             class="flex justify-between items-center border-b pb-2">
          <span>{{ discount.code }} ({{ discount.value * 100 }}%)</span>
          <div class="flex gap-2">
            <button 
              @click="$discountCode.next(discount.code)"
              :class="{'bg-green-600': $discountCode.value === discount.code}"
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
import { BehaviorSubject, combineLatest } from 'rxjs';


type Item = {
  name: string;
  price: number;
};

let newCode = '';
let newDiscount = 0;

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

const $cart = new BehaviorSubject<Item[]>([]);

const addItem = (item: Item) => {
  $cart.next([...$cart.value, item]);
};

const removeItem =  (item: Item) => {
  const index = $cart.value.findIndex(i => i.name === item.name);
  if (index !== -1) {
    $cart.value.splice(index, 1);
  }
  $cart.next([...$cart.value]);
};

let totalPrice = 0;
let ageCheckRequired = false;
let taxes = 0;


const initialDiscountCodes = [
  { code: 'SAVE10', value: 0.1 },
  { code: 'SAVE20', value: 0.2 },
  { code: 'SUMMER25', value: 0.25 }
];

const $discountCodes = new BehaviorSubject<Array<{code: string, value: number}>>(initialDiscountCodes);
const $discountCode = new BehaviorSubject<string | null>(null);

const addDiscountCode = () => {
  const existingDiscount = $discountCodes.value.find(d => d.code === newCode);
  if (!existingDiscount) {
    $discountCodes.next([...$discountCodes.value, { code: newCode, value: newDiscount }]);
    newCode = '';
    newDiscount = 0;
  } 
};

const removeDiscountCode = (code: string) => {
  const updatedCodes = $discountCodes.value.filter(d => d.code !== code);
  $discountCodes.next(updatedCodes);
};

// Replace the existing subscription with this combined one
combineLatest([$cart, $discountCode, $discountCodes]).subscribe(([cart, currentCode, codes]) => {
  totalPrice = cart.reduce((sum, item) => sum + item.price, 0);
  ageCheckRequired = cart.some(item => item.name === "Whiskey");
  const discount = currentCode ? codes.find(d => d.code === currentCode)?.value || 0 : 0;
  totalPrice = Math.round(totalPrice * (1- discount) * 100) / 100;
  taxes = Math.round(totalPrice * 0.19 * 100) / 100;
});

</script>

<style scoped>
/* Optional hover effect for basket */
</style>
