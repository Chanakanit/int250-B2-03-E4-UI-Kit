<script setup></script>

<template>
    <div class="card">
        <h2 class="title">5.Cards</h2>
        <p class="subtitle">Responsive card layout for reusable content blocks such as event, profile, or product cards.</p>
        <div class="card-layout">
            <div class="card bg-neutral-light">
                <div class="flex justify-between items-center">
                    <div class="badges text-primary bg-blue-100">New</div>
                    <div class="reusable">reusable</div>
                </div>
                <p class="card-title">Basic Card</p>
                <p class="card-subtitle">A simple reusable card for general content blocks in a dashboard or landing page.</p>
                <button class="btn btn-detail">View Details</button>
            </div>

            <div class="card bg-neutral-light">
                <div class="flex justify-between items-center">
                    <div class="badges text-primary bg-blue-100">Profile</div>
                    <div class="reusable">reusable</div>
                </div>
                <p class="card-title">Student Profile Card</p>
                <p class="card-subtitle">A profile summary card showing student status, program, and quick information.</p>
                <button class="btn btn-detail">View Details</button>
            </div>

            <div class="card bg-neutral-light">
                <div class="flex justify-between items-center">
                    <div class="badges text-primary bg-blue-100">Event</div>
                    <div class="reusable">reusable</div>
                </div>
                <p class="card-title">Event Card</p>
                <p class="card-subtitle">A reusable event component for workshops, seminars, or hackathon activities.</p>
                <button class="btn btn-detail">View Details</button>
            </div>
        </div>
    </div>
</template>