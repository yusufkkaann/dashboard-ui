<script setup>
import Dashboard from "./components/Dashboard.vue"
</script>

<template>
	<div class="min-h-screen bg-gray-100">
		<div class="flex">
			<!-- sidebar -->
			<div class="w-64 bg-white shadow-sm min-h-screen">
				<!-- sol menü kısmı -->
				<div class="p-4">
					<h2 class="text-xs font-semibold text-gray-500 uppercase tracking-wider mb-4">MENU</h2>
					<nav class="space-y-2">
						<a href="#" class="flex items-center space-x-3 px-3 py-2 text-sm font-medium text-blue-600 bg-blue-50 rounded-md">
							<span>Dashboard</span>
						</a>
						<a href="#" class="flex items-center space-x-3 px-3 py-2 text-sm font-medium text-gray-600 hover:text-gray-900 hover:bg-gray-50 rounded-md">
							<span>Device Management</span>
						</a>
						<a href="#" class="flex items-center space-x-3 px-3 py-2 text-sm font-medium text-gray-600 hover:text-gray-900 hover:bg-gray-50 rounded-md">
							<span>Settings</span>
						</a>
						<a href="#" class="flex items-center space-x-3 px-3 py-2 text-sm font-medium text-gray-600 hover:text-gray-900 hover:bg-gray-50 rounded-md">
							<span>Support</span>
						</a>
					</nav>
				</div>
			</div>

			<!-- sağ kısım -->
			<div class="flex-1">
				<!-- alt menü kısmı -->
				<div class="bg-white border-b border-gray-200 px-6">
					<div class="flex space-x-8">
						<button class="py-3 px-1 border-b-2 border-blue-600 text-sm font-medium text-blue-600">Home</button>
						<button class="py-3 px-1 border-b-2 border-transparent text-sm font-medium text-gray-500 hover:text-gray-700">Analysis</button>
						<button class="py-3 px-1 border-b-2 border-transparent text-sm font-medium text-gray-500 hover:text-gray-700">Settings</button>
						<button class="py-3 px-1 border-b-2 border-transparent text-sm font-medium text-gray-500 hover:text-gray-700">Logs</button>
					</div>
				</div>

				<!-- istenilen tasarım -->
				<div class="p-6">
					<Dashboard />
				</div>
			</div>
		</div>
	</div>
</template>

<style scoped>
.toggle-checkbox:checked {
	right: 0;
	border-color: #10b981;
}
.toggle-checkbox:checked + .toggle-label {
	background-color: #10b981;
}
.toggle-label {
	transition: background-color 0.2s ease-in-out;
}
</style>
