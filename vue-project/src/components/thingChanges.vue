<script setup lang="ts">
import {ref,  watch} from "vue";
import type { TId, TItem } from '@/types/types';

const props = defineProps<{
	list: TItem[]
	selectedChange?: object
}>()

const emit = defineEmits(['update:selectedChange'])

const selectedItem = ref<TItem | null>(null)

watch(
		() => props.selectedChange,
		(newVal) => {
			selectedItem.value = newVal ?? null
		},
		{ immediate: true }
)

const toggleSelected = (item: TItem) => {
	console.log('selectedItem', selectedItem.value)
	if(selectedItem.value?.id === item.id){
		emit('update:selectedChange', null)
	} else {
		emit('update:selectedChange', item)
	}
	
}

const isSelected = (id: TId) => selectedItem.value?.id === id
</script>

<template>
	<div class="thing-change-list">
		<div v-for="item in list"
				 @click="toggleSelected(item)" :key="item.id"
				 :class="{'--selected' : isSelected(item.id)}"
				 class="thing-change__item">
			{{ item.name }}
		</div>
	</div>
</template>

<style scoped>
.thing-change-list {
	display: flex;
	flex-wrap: wrap;
	gap: 20px;
}
.thing-change__item {
	border: 1px solid #2c3e50;
	padding: 10px;
	cursor: pointer;
}
.thing-change__item.--selected {
	background: #e3ffd6;
}
</style>
