<template>
    <v-card class="lowerBar">
        <v-tabs v-model="tab" :bg-color="lowerbar?.color" :color="lowerbar?.colortext" align-tabs="center">
            <v-spacer />
            <div v-for="(menu, index) in lowerbar?.menus" :key="menu?.id || menu?.url || menu?.name || index">
                <v-tab v-if="menu?.active === 'Active'" :value="menu?.value || menu?.url || menu?.name || index" :href="menu?.url || '#'" :style="{ color: lowerbar?.colortext || 'white' }">
                    {{ menu?.name || '' }}
                </v-tab>
            </div>
        </v-tabs>
    </v-card>
</template>

<script setup>
    import {
        computed,
        ref
    } from 'vue'

    const tab = ref(null)

    const {
        $directus,
        $readItem,
    } = useNuxtApp()

    const {
        data: lowerbar
    } = await useAsyncData('lowerbar', () => {
        return $directus.request($readItem('navigation', '134'))
    })
</script>
