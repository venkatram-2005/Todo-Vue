<template>
    <div class="flex gap-2">
        <InputText
            v-model="title"
            placeholder="Add a new task"
            class="flex-1"
            @keyup.enter="submit"
        />

        <Button
            icon="pi pi-plus"
            label="Add Task"
            @click="submit"
        />
    </div>

</template>

<script setup lang="ts">
    import {ref} from 'vue';
    import InputText from 'primevue/inputtext';
    import Button from 'primevue/button';

    const emit = defineEmits<{
        (e: 'add', title: string): void
    }>()

    const title = ref('');

    const submit = () => {
        if(!title.value.trim()) return
        emit('add', title.value.trim())
        title.value = ''
    }
</script>