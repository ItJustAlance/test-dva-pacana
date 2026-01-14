<script setup lang="ts">
import {TItem} from "@/types/types.ts";

const props = defineProps<{
	list: TItem[],
	total: number
}>()

</script>

<template>
	<div class="selected-user-thing">
		<div v-for="item in list" :key="item.id" class="user-thing-box">
			{{ item.name }}
		</div>
		<div class="selected-user-thing__total">
			selected {{ list.length }} / {{ total }}
		</div>
	</div>
</template>

<style scoped>
.selected-user-thing {
	display: flex;
	flex-wrap: wrap;
	gap: 10px;
}

.user-thing-box {
	border: 1px solid #000;
	padding: 10px;
}

.selected-user-thing__total {
	width: 100%;
	text-align: center;
	font-weight: bold;
}
</style>
