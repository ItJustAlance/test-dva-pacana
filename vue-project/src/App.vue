<script setup lang="ts">
import SelectedUserThings from "@/components/selectedUserThings.vue";
import ThingUser from "@/components/thingUser.vue";
import ThingChanges from "@/components/thingChanges.vue";
import {computed, ref} from "vue";
import type {TItem} from "@/types/types.ts";

const selectedUserIds = ref<number[]>([]);
const selectedThingChangeItem = ref<TItem | null>(null)

const thingUserList = ref([
	{
		"id": 1,
		"name": "Shoes 1"
	},
	{
		"id": 2,
		"name": "Shoes 2"
	},
	{
		"id": 3,
		"name": "Shoes 3"
	},
	{
		"id": 4,
		"name": "Shoes 4"
	},
	{
		"id": 5,
		"name": "T-shirt 1"
	},
	{
		"id": 6,
		"name": "T-shirt 2"
	},
	{
		"id": 7,
		"name": "T-shirt 3"
	},
	{
		"id": 8,
		"name": "T-shirt 4"
	}
])

const thingChangesList = ref([
	{
		"id": 1,
		"name": "Shoes 1"
	},
	{
		"id": 2,
		"name": "Shoes 2"
	},
	{
		"id": 3,
		"name": "Shoes 3"
	},
	{
		"id": 4,
		"name": "Shoes 4"
	},
	{
		"id": 5,
		"name": "T-shirt 1"
	},
	{
		"id": 6,
		"name": "T-shirt 2"
	},
	{
		"id": 7,
		"name": "T-shirt 3"
	},
	{
		"id": 8,
		"name": "T-shirt 4"
	}
])

const selectedUserItems = computed(() => thingUserList.value.filter(el => selectedUserIds.value.includes(el.id)))


</script>

<template>
  <div class="container">
		<div class="row-top">
			<div class="col-selected-user">
				<selected-user-things :list="selectedUserItems" :total="thingUserList.length" />
			</div>
			<div class="col-selected-change">
				<div v-if="selectedThingChangeItem" class="col-selected-change__item">
						{{ selectedThingChangeItem?.name }}
				</div>
			</div>
		</div>
		<div class="content">
			<div class="col-user">
				<thing-user :list="thingUserList" v-model:selectedIds="selectedUserIds" />
			</div>
			<div class="col-change">
				<thing-changes :list="thingChangesList" v-model:selectedChange="selectedThingChangeItem" />
			</div>
		</div>
	</div>
</template>

<style scoped>
	.container {
		width: 100%;
		max-width: 1440px;
		margin: 0 auto;
	}
	.col-selected-user {
		border: 1px solid #000;
		padding: 10px;
		flex: 0 0 auto;
		max-width: calc(50% - 10px);
	}
	.col-selected-change {
		border: 1px solid #000;
		padding: 10px;
		flex: 0 0 40%;
		margin-left: auto;
	}
	.row-top {
		display: flex;
		width: 100%;
		margin-bottom: 20px;
	}
	.content {
		display: flex;
		width: 100%;
		gap: 20px
	}
	.col-user {
		border: 1px solid #000;
		padding: 10px;
		flex: 0 0 calc(50% - 10px);
	}
	.col-change {
		border: 1px solid #000;
		padding: 10px;
		flex: 0 0 calc(50% - 10px);
	}
</style>
