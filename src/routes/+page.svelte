<script>
	import { goto } from '$app/navigation';
	import { onMount } from 'svelte';

	const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:3000';
	
	let stats = $state({
		totalProducts: 0,
		totalOrders: 0,
		lowStock: 0
	});

	onMount(async () => {
		try {
			const [itemsRes, ordersRes] = await Promise.all([
				fetch(`${API_URL}/items`),
				fetch(`${API_URL}/orders`)
			]);
			const items = await itemsRes.json();
			const orders = await ordersRes.json();
			
			stats.totalProducts = items.length;
			stats.totalOrders = orders.length;
			stats.lowStock = items.filter(i => i.stock < 5).length;
		} catch (err) {
			console.error('Error loading stats:', err);
		}
	});
</script>

<div class="p-8">
	<!-- Dashboard Header -->
	<div class="mb-8">
		<h1 class="text-4xl font-black text-gray-900 mb-2">Dashboard</h1>
		<p class="text-gray-600 text-lg">Bienvenido a MarketHub</p>
	</div>

	<!-- Stats Cards -->
	<div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
		<div class="bg-white rounded-xl shadow-lg p-6 border-l-4 border-orange-500">
			<div class="flex items-center justify-between">
				<div>
					<p class="text-gray-600 text-sm font-semibold mb-1">Total Productos</p>
					<p class="text-3xl font-black text-gray-900">{stats.totalProducts}</p>
				</div>
				<div class="text-4xl">📦</div>
			</div>
		</div>
		
		<div class="bg-white rounded-xl shadow-lg p-6 border-l-4 border-red-500">
			<div class="flex items-center justify-between">
				<div>
					<p class="text-gray-600 text-sm font-semibold mb-1">Total Pedidos</p>
					<p class="text-3xl font-black text-gray-900">{stats.totalOrders}</p>
				</div>
				<div class="text-4xl">📋</div>
			</div>
		</div>
		
		<div class="bg-white rounded-xl shadow-lg p-6 border-l-4 border-amber-500">
			<div class="flex items-center justify-between">
				<div>
					<p class="text-gray-600 text-sm font-semibold mb-1">Stock Bajo</p>
					<p class="text-3xl font-black text-gray-900">{stats.lowStock}</p>
				</div>
				<div class="text-4xl">⚠️</div>
			</div>
		</div>
	</div>

	<!-- Quick Actions -->
	<div class="grid md:grid-cols-2 gap-6">
		<div class="bg-white rounded-xl shadow-lg p-8">
			<h2 class="text-2xl font-black text-gray-900 mb-4">Gestión de Productos</h2>
			<p class="text-gray-600 mb-6">Administra tu inventario, agrega nuevos productos y controla las existencias.</p>
			<button 
				onclick={() => goto('/seller')}
				class="w-full bg-gradient-to-r from-orange-500 to-red-600 hover:from-orange-600 hover:to-red-700 text-white py-4 rounded-lg font-bold text-lg shadow-lg hover:shadow-xl transition-all"
			>
				Ir al Panel Administrador →
			</button>
		</div>

		<div class="bg-white rounded-xl shadow-lg p-8">
			<h2 class="text-2xl font-black text-gray-900 mb-4">Realizar Compras</h2>
			<p class="text-gray-600 mb-6">Explora el catálogo completo y realiza tus pedidos de manera rápida.</p>
			<button 
				onclick={() => goto('/customer')}
				class="w-full bg-gradient-to-r from-red-500 to-orange-600 hover:from-red-600 hover:to-orange-700 text-white py-4 rounded-lg font-bold text-lg shadow-lg hover:shadow-xl transition-all"
			>
				Ir a Comprar →
			</button>
		</div>
	</div>
</div>
