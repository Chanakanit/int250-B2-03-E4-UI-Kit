<script setup></script>

<template>
    <div class="card">
        <h2 class="title">3.Alerts</h2>
        <p class="subtitle">Reusable feedback messages for success, warning, or error states.</p>
        <div class="alert success border-green-300">
            <p class=" font-bold">Success Alert</p>
            <p class=" text-xs">Your profile has updated successfully.</p>
        </div>
        <div class="alert warning border-yellow-300">
            <p class=" font-bold">Warning Alert</p>
            <p class=" text-xs">Plase review the form before submitting.</p>
        </div>
        <div class="alert error border-red-300">
            <p class=" font-bold">Error Alert</p>
            <p class=" text-xs">Something went wrong. Please try again later.</p>
        </div>
    </div>
</template>