<script setup></script>

<template>
    <div class="card">
        <h2 class="title">6.Responsive Layout Simple</h2>
        <p class="subtitle">A reusable section layout with content on the left and summary panel on the right.</p>
        <div class="card-layout">
            <div class="card bg-neutral-light md:col-span-2">
                <h2 class="card-title">Main Content Area</h2>
                <p class="card-subtitle">
                    This area can used for dashboard content, a feature section, course details, or product descriptions. It demonstrates a simple reusable container pattern with consistent padding, rounded corners, and spacing.
                </p>
            </div>
            <div class="card border-primary bg-primary">
                <h2 class="card-title text-white">Summary Panel</h2>
                <p class="text-xs text-white">
                    This panel can be reused for quick state, announcements, or call-to-action content.
                </p>
                <button class="btn btn-outline">Learn More</button>
            </div>
        </div>
    </div>
</template>