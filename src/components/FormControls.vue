<script setup></script>

<template>
    <div class="card">
        <h2 class="title">4.Form Controls</h2>
        <p class="subtitle">Consistent from pattern with labels, helper text, and validation style.</p>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div class="flex flex-col gap-y-2">
                <label for="fullName">Full name</label>
                <input type="text" id="fullName" placeholder="Enter your full name">
                <p class=" text-xs text-gray-500">Use a clear and complete student name.</p>
            </div>
            <div class="flex flex-col gap-y-2">
                <label for="mail">Email Address</label>
                <input type="text" id="email" placeholder="Enter you email">
                <p class=" text-xs text-gray-500">Example: student@mail.kmutt.ac.th</p>
            </div>
        </div>
        <div class="flex flex-col gap-y-2">
            <label for="role">Role</label>
            <select id="role">
                <option value="">Select your role</option>
            </select>
        </div>
        <div class="flex flex-col gap-y-2">
            <label for="message">Message</label>
            <textarea id="message" placeholder="Write your message here" class="h-24"></textarea>
        </div>
        <p class="text-red-500 text-xs">This is an example of validation/helper text styling.</p>
        <button class="btn btn-primary">Submit Form</button>
    </div>
</template>