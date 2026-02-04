<template>
    <div class="min-h-screen bg-gray-50">
        <AppNavbar v-if="authStore.isAuthenticated" />
        <main>
            <router-view />
        </main>
    </div>
</template>

<script setup>
import { useAuthStore } from './stores/auth';
import AppNavbar from './components/AppNavbar.vue';

const authStore = useAuthStore();
</script>
