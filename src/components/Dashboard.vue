<template>
	<div class="bg-white p-6 rounded-lg shadow-sm">
		<!-- Traffic Statistics Cards -->
		<div class="grid grid-cols-4 gap-4 mb-6">
			<!-- Total Traffic Card -->
			<div class="bg-white border border-gray-200 rounded-lg p-4 shadow-sm">
				<div class="flex items-center justify-between">
					<div class="flex items-center">
						<div class="w-1 h-6 rounded-full mr-3"></div>
						<h3 class="text-sm font-semibold text-gray-900">Total Traffic</h3>
					</div>
					<div class="flex items-center space-x-4">
						<div class="flex items-center space-x-1">
							<span class="text-xs text-gray-600">Down:</span>
							<span class="text-sm font-medium text-blue-600">4.2 Kbps</span>
						</div>
						<div class="flex items-center space-x-1">
							<span class="text-xs text-gray-600">Up:</span>
							<span class="text-sm font-medium text-blue-600">6 Kbps</span>
						</div>
					</div>
				</div>
			</div>

			<!-- TCP Traffic Card -->
			<div class="bg-white border border-gray-200 rounded-lg p-4 shadow-sm">
				<div class="flex items-center justify-between">
					<h3 class="text-sm font-semibold text-gray-900">TCP Traffic</h3>
					<div class="flex items-center space-x-4">
						<div class="flex items-center space-x-1">
							<span class="text-xs text-gray-600">Down:</span>
							<span class="text-sm font-medium text-pink-500">4.2 Kbps</span>
						</div>
						<div class="flex items-center space-x-1">
							<span class="text-xs text-gray-600">Up:</span>
							<span class="text-sm font-medium text-purple-600">6 Kbps</span>
						</div>
					</div>
				</div>
			</div>

			<!-- UDP Traffic Card -->
			<div class="bg-white border border-gray-200 rounded-lg p-4 shadow-sm">
				<div class="flex items-center justify-between">
					<h3 class="text-sm font-semibold text-gray-900">UDP Traffic</h3>
					<div class="flex items-center space-x-4">
						<div class="flex items-center space-x-1">
							<span class="text-xs text-gray-600">Down:</span>
							<span class="text-sm font-medium text-green-600">4.2 Kbps</span>
						</div>
						<div class="flex items-center space-x-1">
							<span class="text-xs text-gray-600">Up:</span>
							<span class="text-sm font-medium text-yellow-600">6 Kbps</span>
						</div>
					</div>
				</div>
			</div>

			<!-- RTT Card -->
			<div class="bg-white border border-gray-200 rounded-lg p-4 shadow-sm">
				<div class="flex items-center justify-between">
					<h3 class="text-sm font-semibold text-gray-900">RTT</h3>
					<div class="flex items-center space-x-4">
						<div class="flex items-center space-x-1">
							<span class="text-xs text-gray-600">LAN:</span>
							<span class="text-sm font-medium text-blue-600">1 ms</span>
						</div>
						<div class="flex items-center space-x-1">
							<span class="text-xs text-gray-600">WAN:</span>
							<span class="text-sm font-medium text-gray-700">1 ms</span>
						</div>
					</div>
				</div>
			</div>
		</div>

		<!-- Tab Navigation -->
		<div class="flex space-x-8 mb-6 border-b border-gray-200">
			<button v-for="tab in tabs" :key="tab" @click="activeTab = tab" :class="['pb-2 px-1 text-sm font-medium border-b-2 transition-colors', activeTab === tab ? 'text-blue-600 border-blue-600' : 'text-gray-500 border-transparent hover:text-gray-700']">
				{{ tab }}
			</button>
		</div>

		<!-- Charts Container -->
		<div class="space-y-8">
			<!-- Total Download Chart -->
			<div class="relative">
				<div class="bg-gray-50 rounded p-8">
					<!-- Pause button in top right corner -->
					<button class="absolute top-5 right-[20px] flex items-center justify-center p-2 bg-blue-600 text-white rounded hover:bg-blue-700 z-10">
						<svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
							<path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zM7 8a1 1 0 012 0v4a1 1 0 11-2 0V8zM11 8a1 1 0 112 0v4a1 1 0 11-2 0V8z" clip-rule="evenodd" />
						</svg>
					</button>

					<div class="flex items-center justify-between mb-4">
						<h3 class="text-lg font-black text-gray-900">Total Download</h3>
					</div>

					<div class="relative">
						<apexchart type="line" :options="downloadChartOptions" :series="downloadSeries" height="250" />

						<!-- Chart control buttons -->
						<div class="absolute top-[-10px] right-2 flex space-x-1">
							<button class="p-1 text-gray-400 hover:text-gray-600 bg-white rounded shadow-sm">
								<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0zM10 7v3m0 0v3m0-3h3m-3 0H7" />
								</svg>
							</button>
							<button class="p-1 text-gray-400 hover:text-gray-600 bg-white rounded shadow-sm">
								<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0zM10 10v4m0 0h4m-4 0H6" />
								</svg>
							</button>
							<button class="p-1 text-gray-400 hover:text-gray-600 bg-white rounded shadow-sm">
								<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 16V4m0 0L3 8m4-4l4 4m6 0v12m0 0l4-4m-4 4l-4-4" />
								</svg>
							</button>
							<button class="p-1 text-gray-400 hover:text-gray-600 bg-white rounded shadow-sm">
								<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 8V4m0 0h4M4 4l5 5m11-1V4m0 0h-4m4 0l-5 5M4 16v4m0 0h4m-4 0l5-5m11 5l-5-5m5 5v-4m0 4h-4" />
								</svg>
							</button>
							<button class="p-1 text-gray-400 hover:text-gray-600 bg-white rounded shadow-sm">
								<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 10h16M4 14h16M4 18h16" />
								</svg>
							</button>
						</div>
					</div>
				</div>
			</div>

			<!-- Total Upload Chart -->
			<div class="relative">
				<div class="bg-gray-50 rounded p-8">
					<!-- Pause button in top right corner -->
					<button class="absolute top-5 right-[20px] flex items-center justify-center p-2 bg-blue-600 text-white rounded hover:bg-blue-700 z-10">
						<svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
							<path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zM7 8a1 1 0 012 0v4a1 1 0 11-2 0V8zM11 8a1 1 0 112 0v4a1 1 0 11-2 0V8z" clip-rule="evenodd" />
						</svg>
					</button>

					<div class="flex items-center justify-between mb-4">
						<h3 class="text-lg font-black text-gray-900">Total Upload</h3>
					</div>

					<div class="relative">
						<apexchart type="line" :options="uploadChartOptions" :series="uploadSeries" height="250" />

						<!-- Chart control buttons -->
						<div class="absolute top-[-10px] right-2 flex space-x-1">
							<button class="p-1 text-gray-400 hover:text-gray-600 bg-white rounded shadow-sm">
								<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0zM10 7v3m0 0v3m0-3h3m-3 0H7" />
								</svg>
							</button>
							<button class="p-1 text-gray-400 hover:text-gray-600 bg-white rounded shadow-sm">
								<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0zM10 10v4m0 0h4m-4 0H6" />
								</svg>
							</button>
							<button class="p-1 text-gray-400 hover:text-gray-600 bg-white rounded shadow-sm">
								<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 16V4m0 0L3 8m4-4l4 4m6 0v12m0 0l4-4m-4 4l-4-4" />
								</svg>
							</button>
							<button class="p-1 text-gray-400 hover:text-gray-600 bg-white rounded shadow-sm">
								<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 8V4m0 0h4M4 4l5 5m11-1V4m0 0h-4m4 0l-5 5M4 16v4m0 0h4m-4 0l5-5m11 5l-5-5m5 5v-4m0 4h-4" />
								</svg>
							</button>
							<button class="p-1 text-gray-400 hover:text-gray-600 bg-white rounded shadow-sm">
								<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 10h16M4 14h16M4 18h16" />
								</svg>
							</button>
						</div>
					</div>
				</div>
			</div>
		</div>
	</div>
</template>

<script setup>
import { ref, computed } from "vue"

const activeTab = ref("Total")
const tabs = ["Total", "TCP", "UDP", "RTT", "Loss", "Session"]

const dateLabels = ["17 Apr", "18 Apr", "19 Apr", "20 Apr", "21 Apr", "22 Apr", "23 Apr", "24 Apr", "25 Apr", "26 Apr", "27 Apr", "28 Apr", "29 Apr", "30 Apr"]

// rastgele veriler
const downloadMaxData = [9500, 7200, 3000, 8500, 1200, 6800, 4200, 9000, 5000, 7500, 2000, 8300, 6000, 9500]
const downloadAvgData = [7200, 5000, 2000, 6200, 1000, 4500, 3000, 7000, 3500, 5200, 1500, 6000, 4000, 7500]

const uploadMaxData = [8000, 6000, 2500, 7000, 1000, 5600, 3800, 7800, 4500, 6800, 1800, 7200, 4800, 8200]
const uploadAvgData = [6000, 4200, 1500, 5200, 800, 3400, 2200, 5800, 2800, 4600, 1200, 5000, 3200, 6500]

// download kısmı
const downloadChartOptions = computed(() => ({
	chart: {
		type: "line",
		height: 250,
		zoom: {
			enabled: true,
		},
		toolbar: {
			show: false,
		},
		background: "transparent",
	},
	stroke: {
		curve: "straight",
		width: 2,
	},
	colors: ["#f59e0b", "#ec4899"],
	grid: {
		show: true,
		borderColor: "#d1d5db",
		strokeDashArray: 0, // Düz çizgi
		position: "back",
		row: {
			colors: ["transparent", "transparent"],
			opacity: 0.8, // Daha belirgin
		},
		column: {
			colors: ["transparent", "transparent"],
			opacity: 0.8,
		},
		xaxis: {
			lines: {
				show: false,
			},
		},
		yaxis: {
			lines: {
				show: true,
			},
		},
	},
	xaxis: {
		categories: dateLabels,
		labels: {
			style: {
				colors: "#6b7280",
				fontSize: "12px",
			},
		},
		axisBorder: {
			show: true,
			color: "#d1d5db", // Daha koyu gri
			width: 2, // Daha kalın çizgi
		},
		axisTicks: {
			show: false,
		},
	},
	yaxis: {
		min: 100,
		max: 100000,
		tickAmount: 3, // Bu sayede 4 değer çıkar (min dahil)
		logarithmic: true,
		labels: {
			formatter: function (value) {
				if (value >= 100000) {
					return "100 Mbps"
				} else if (value >= 10000) {
					return "10 Mbps"
				} else if (value >= 1000) {
					return "1 Mbps"
				} else if (value >= 100) {
					return "100 Kbps"
				}
				return ""
			},
			style: {
				colors: "#6b7280",
				fontSize: "12px",
			},
		},
	},

	legend: {
		position: "bottom",
		horizontalAlign: "center",
		markers: {
			radius: 6,
		},
		labels: {
			colors: "#6b7280",
		},
	},
	tooltip: {
		enabled: true,
		theme: "light",
	},
	dataLabels: {
		enabled: false,
	},
}))

// spread ile üstüne yazdık
const uploadChartOptions = computed(() => ({
	...downloadChartOptions.value,
}))

const downloadSeries = computed(() => [
	{
		name: "MAX",
		data: downloadMaxData,
	},
	{
		name: "AVG",
		data: downloadAvgData,
	},
])

const uploadSeries = computed(() => [
	{
		name: "MAX",
		data: uploadMaxData,
	},
	{
		name: "AVG",
		data: uploadAvgData,
	},
])
</script>
