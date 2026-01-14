<script setup lang="ts">
import {ref, watch} from "vue";
import type { TId, TItem } from '@/types/types';

const props = defineProps<{
	list: TItem[]
	selectedIds?: TId[]
}>()

const emit = defineEmits(['update:selectedIds'])

const selectedSet = ref<Set<TId>>(new Set(props.selectedIds ?? []))

watch(
		() => props.selectedIds,
		(newVal) => {
			selectedSet.value = new Set(newVal ?? [])
		},
		{ immediate: true }
)

const toggleSelected = (id: TId) => {
	if (selectedSet.value.has(id) ) {
		selectedSet.value.delete(id)
	} else if(props.selectedIds.length < 6) {
		selectedSet.value.add(id)
	}
	emit('update:selectedIds', Array.from(selectedSet.value))
}

const isSelected = (id: TId) => selectedSet.value.has(id)


</script>

<template>
	<div class="thing-user-list">
		<div v-for="item in list"
				 @click="toggleSelected(item.id)" :key="item.id"
				 :class="{'--selected' : isSelected(item.id)}"
				 class="thing-user__item">
		 {{ item.name }}
		</div>
	</div>
</template>

<style scoped>
.thing-user-list {
	display: flex;
	flex-wrap: wrap;
	gap: 20px;
}
.thing-user__item {
	border: 1px solid #2c3e50;
	padding: 10px;
	cursor: pointer;
}
.thing-user__item.--selected {
	background: #e3ffd6;
}
</style>
