<template>
 <header class="bg-gray-300 pb-[16px]">
   <div class="bg-white rounded-[10px]" style="max-width: 1360px; margin: 0 auto;">
     <div class="max-w-7xl mx-auto px-4 py-1">
       <div class="flex justify-between items-center text-[14px]">
         <div class="flex items-center gap-6">
           <div class="w-[104px] h-[28px] bg-[#EBEEF6] rounded-md"><p class="mt-[4px] ml-[22px]">Hotline 24/7</p></div>
           <span class="text-black font-bold font-[12px]">(020) 3598 35 46</span>
         </div>

         <div class="flex">
           <div class="flex mr-[25px] gap-[19px]">
             <p>Sell on Swoo</p>
             <p>Order Tracki</p>
           </div>
           <select class="ml-[8px]">
             <option>USD</option>
             <option>RUS</option>
             <option>UZB</option>
           </select>
           <span class="h-[20px] ml-[8px] w-[1px] bg-gray-300"></span>
           <select class="ml-[8px]">
             <option>ENG</option>
             <option>RUS</option>
             <option>UZB</option>
           </select>
         </div>
       </div>
     </div>


     <div class="bg-white shadow-sm">
       <div class="max-w-7xl mx-auto px-4 py-3">
         <div class="flex items-center justify-between">
           <img src="/src/assets/Link.svg" alt="">

           <nav class="flex items-center gap-8 text-[14px] font-bold">
             <a href="#" class="">HOMES</a>
             <span class="">PAGES ▼</span>
             <span class="">PRODUCTS ▼</span>
             <a href="#" class="">CONTACT</a>
           </nav>

           <img src="/src/assets/div.side-nav.svg" alt="">
         </div>
       </div>
     </div>

     <div style="max-width: 1360px; margin: 0 auto" class="bg-[#1ABA1A] rounded-[10px] py-4">
       <div class="max-w-7xl mx-auto px-4 mt-[16px]">
         <div class="flex">
           <div class="flex bg-white items-center px-4 py-3 rounded-s-full">
             <select class="font-bold text-sm outline-none">
               <option>All Categories</option>
             </select>
           </div>
           <input  class="outline-none w-[359px]">


           <div class="flex ml-[74px] items-center gap-[90px] px-6 text-xs font-medium text-white">
             <span>FREE SHIPPING OVER $100</span>
             <span>30-DAYS MONEY BACK</span>
             <span>100% SECURE PAYMENT</span>
           </div>
         </div>
       </div>
     </div>

   </div>

 </header>
</template>

<script>
export default {
  name: 'SwooWebsite'
}
</script>