<script setup></script>

<template>
    <div class="mt-25">
        <div class="flex justify-between">
            <div class="border-b border-zinc-300 p-3 pr-0">
                <input type="text" placeholder="Search" class="focus:outline-0 w-60">
                <font-awesome-icon icon="fa-solid fa-magnifying-glass" class="text-zinc-300 text-2xl" />
            </div>
            <button class="px-12 bg-black rounded-md text-white">Upload</button>
        </div>
        <div class="grid grid-cols-3 gap-5 mt-10">
            <img class="object-cover h-60 w-full" src="../assets/pic1.jpg" alt="">
            <img class="object-cover h-60 w-full" src="../assets/pic2.jpg" alt="">
            <img class="object-cover h-60 w-full" src="../assets/pic3.jpg" alt="">
            <img class="object-cover h-60 w-full" src="../assets/pic4.jpg" alt="">
            <img class="object-cover h-60 w-full" src="../assets/pic5.jpg" alt="">
            <img class="object-cover h-60 w-full" src="../assets/pic6.jpg" alt="">
        </div>
    </div>
</template>

<style scoped></style>
