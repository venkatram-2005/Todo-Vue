<template>
    <InputText
        v-model="filters.global.value"
        placeholder="Search tasks"
        class="mb-4 w-full"
    />

    <!-- Filter Row Above Table -->
    <div class="mb-4 flex justify-center">
        <SelectButton
            v-model="filters.completed.value"
            :options="[
                { label: 'All', value: null },
                { label: 'Active', value: false },
                { label: 'Completed', value: true }
            ]"
            optionLabel="label"
            optionValue="value"
            :allowEmpty="false"
        />
    </div>

    <DataTable
        :value="todos"
        dataKey="id"
        v-model:filters="filters"
        :globalFilterFields="['title']"
        sortMode="multiple"
        removableSort
        stripedRows
    >

        <!-- Completed -->
        <Column field="completed" header="Done" style="width: 100px">
            <template #body="{data}">
                <div class="flex justify-center">
                    <Checkbox v-model="data.completed" binary/>
                </div>
            </template>
        </Column>

        <!-- Title -->

        <Column field="title" header="Task" sortable>

            <template #body="{data}">
                <span
                    v-if="editingId !== data.id"
                    :class="{'line-through text-gray-400' : data.completed}"
                    class="cursor-pointer"
                    @dblclick="
                    editingId = data.id;
                    editTitle = data.title
                    "
                >
                    {{ data.title }}
                </span>

                <InputText
                    v-else
                    v-model="editTitle"
                    class="w-full"
                    @keyup.enter="
                        data.title = editTitle;
                        editingId = null
                    "

                    @blur="editingId = null"
                />
            </template>
        </Column>

        <!-- Actions -->

        <Column header="Actions" style="width: 80px">

            <template #body="{data}">
                <Button
                    icon="pi pi-trash"
                    severity="danger"
                    text
                    @click="emit('remove', data.id)"
                />
            </template>
        </Column>
    </DataTable>
</template>

<script setup lang="ts">
    import { ref } from 'vue'
    import type { Todo } from '../types/todo';
    import Checkbox from 'primevue/checkbox';
    import InputText from 'primevue/inputtext';
    import DataTable from 'primevue/datatable';
    import Button from 'primevue/button';
    import SelectButton from 'primevue/selectbutton';
    import Column from 'primevue/column';

    defineProps<{
        todos: Todo[]
    }>()

    const emit = defineEmits<{
        (e: 'remove', id: number): void
    }>()

    const editingId = ref<number | null>(null);
    const editTitle = ref('')

    // DataTable Filters
    const filters = ref({
        global: { value: null, matchMode: 'contains' },
        title: { value: null, matchMode: 'contains' },
        completed: { value: null, matchMode: 'equals' }
    })

</script>