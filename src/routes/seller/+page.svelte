<script>
	import { onMount } from 'svelte';

	const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:3000';

	let items = $state([]);
	let orders = $state([]);
	let showModal = $state(false);
	let newItem = $state({
		name: '',
		description: '',
		price: 0,
		stock: 0
	});
	let loading = $state(false);
	let error = $state('');
	let success = $state('');

	onMount(() => {
		loadItems();
		loadOrders();
	});

	async function loadItems() {
		try {
			const response = await fetch(`${API_URL}/items`);
			items = await response.json();
		} catch (err) {
			error = 'Error al cargar productos: ' + err.message;
		}
	}

	async function loadOrders() {
		try {
			const response = await fetch(`${API_URL}/orders`);
			orders = await response.json();
		} catch (err) {
			error = 'Error al cargar pedidos: ' + err.message;
		}
	}

	async function addItem() {
		if (!newItem.name || newItem.price <= 0 || newItem.stock < 0) {
			error = 'Completa todos los campos correctamente';
			return;
		}

		loading = true;
		error = '';

		try {
			const response = await fetch(`${API_URL}/items`, {
				method: 'POST',
				headers: { 'Content-Type': 'application/json' },
				body: JSON.stringify(newItem)
			});

			if (!response.ok) throw new Error('Error al crear producto');

			newItem = { name: '', description: '', price: 0, stock: 0 };
			showModal = false;
			success = '✅ Producto agregado exitosamente';
			setTimeout(() => success = '', 3000);
			await loadItems();
		} catch (err) {
			error = 'Error al agregar producto: ' + err.message;
		} finally {
			loading = false;
		}
	}

	async function deleteItem(id) {
		if (!confirm('¿Eliminar este producto permanentemente?')) return;

		try {
			const response = await fetch(`${API_URL}/items/${id}`, {
				method: 'DELETE'
			});

			if (!response.ok) throw new Error('Error al eliminar producto');

			success = '✅ Producto eliminado';
			setTimeout(() => success = '', 3000);
			await loadItems();
		} catch (err) {
			error = 'Error al eliminar: ' + err.message;
		}
	}
</script>

<div class="p-8">
	<!-- Header -->
	<div class="mb-6 flex justify-between items-center">
		<div>
			<h1 class="text-3xl font-black text-gray-900 mb-1">Gestión de Productos</h1>
			<p class="text-gray-600">Administra tu inventario</p>
		</div>
		<button 
			onclick={() => showModal = true}
			class="bg-gradient-to-r from-orange-500 to-red-600 hover:from-orange-600 hover:to-red-700 text-white px-6 py-3 rounded-lg font-bold shadow-lg hover:shadow-xl transition-all"
		>
			➕ Agregar Producto
		</button>
	</div>

	{#if error}
		<div class="mb-4 bg-red-50 border-l-4 border-red-500 p-4 rounded-lg">
			<p class="text-red-800 font-semibold">{error}</p>
		</div>
	{/if}

	{#if success}
		<div class="mb-4 bg-green-50 border-l-4 border-green-500 p-4 rounded-lg">
			<p class="text-green-800 font-semibold">{success}</p>
		</div>
	{/if}

	<!-- Products Table -->
	<div class="bg-white rounded-lg shadow-lg mb-8 overflow-hidden">
		<div class="overflow-x-auto">
			<table class="w-full">
				<thead class="bg-gradient-to-r from-orange-500 to-red-600 text-white">
					<tr>
						<th class="px-6 py-4 text-left font-bold">Producto</th>
						<th class="px-6 py-4 text-left font-bold">Descripción</th>
						<th class="px-6 py-4 text-left font-bold">Precio</th>
						<th class="px-6 py-4 text-left font-bold">Existencias</th>
						<th class="px-6 py-4 text-center font-bold">Acciones</th>
					</tr>
				</thead>
				<tbody>
					{#each items as item (item.id)}
						<tr class="border-b hover:bg-gray-50 transition-colors">
							<td class="px-6 py-4 font-bold text-gray-900">{item.name}</td>
							<td class="px-6 py-4 text-gray-600">{item.description || 'Sin descripción'}</td>
							<td class="px-6 py-4 font-bold text-orange-600">${item.price}</td>
							<td class="px-6 py-4">
								<span class="px-3 py-1 rounded-full text-sm font-bold {item.stock > 10 ? 'bg-green-100 text-green-800' : item.stock > 0 ? 'bg-yellow-100 text-yellow-800' : 'bg-red-100 text-red-800'}">
									{item.stock} unidades
								</span>
							</td>
							<td class="px-6 py-4 text-center">
								<button 
									onclick={() => deleteItem(item.id)}
									class="bg-red-500 hover:bg-red-600 text-white px-4 py-2 rounded-lg font-semibold transition-colors"
								>
									🗑️ Eliminar
								</button>
							</td>
						</tr>
					{:else}
						<tr>
							<td colspan="5" class="px-6 py-12 text-center text-gray-500">
								<div class="text-5xl mb-4">📦</div>
								<p class="font-semibold">No hay productos registrados</p>
							</td>
						</tr>
					{/each}
				</tbody>
			</table>
		</div>
	</div>

	<!-- Orders Section -->
	<div class="bg-white rounded-lg shadow-lg p-6">
		<h2 class="text-2xl font-black text-gray-900 mb-6">Pedidos Recibidos ({orders.length})</h2>
		<div class="space-y-4">
			{#each orders as order (order.id)}
				<div class="border-l-4 border-orange-500 bg-orange-50 p-4 rounded-r-lg">
					<div class="flex justify-between items-start mb-3">
						<div>
							<h3 class="font-bold text-gray-900 text-lg">{order.item?.name || 'Producto no disponible'}</h3>
							<p class="text-gray-600 text-sm">Cantidad: <span class="font-bold text-orange-600">{order.quantity}</span></p>
						</div>
						<span class="text-sm text-gray-500">{new Date(order.createdAt).toLocaleDateString()}</span>
					</div>
					<div class="grid md:grid-cols-3 gap-4 text-sm">
						<div>
							<span class="text-gray-600 font-semibold">Cliente:</span>
							<p class="text-gray-900 font-bold">{order.customerName}</p>
						</div>
						<div>
							<span class="text-gray-600 font-semibold">Dirección:</span>
							<p class="text-gray-900">{order.customerAddress}</p>
						</div>
						<div>
							<span class="text-gray-600 font-semibold">Teléfono:</span>
							<p class="text-gray-900">{order.customerPhone}</p>
						</div>
					</div>
				</div>
			{:else}
				<div class="text-center py-12 text-gray-500">
					<div class="text-5xl mb-4">📋</div>
					<p class="font-semibold">No hay pedidos todavía</p>
				</div>
			{/each}
		</div>
	</div>
</div>

<!-- Modal -->
{#if showModal}
	<div 
		class="fixed inset-0 bg-black/50 flex items-center justify-center z-50 p-4" 
		role="button"
		tabindex="0"
		onclick={() => showModal = false}
		onkeydown={(e) => e.key === 'Escape' && (showModal = false)}
	>
		<div class="bg-white rounded-xl shadow-2xl max-w-2xl w-full p-8" onclick={(e) => e.stopPropagation()} role="dialog" aria-modal="true" aria-labelledby="modal-title">
			<div class="flex justify-between items-center mb-6">
				<h2 id="modal-title" class="text-2xl font-black text-gray-900">Nuevo Producto</h2>
				<button onclick={() => showModal = false} class="text-gray-500 hover:text-gray-700 text-2xl" aria-label="Cerrar modal">×</button>
			</div>
			
			<form onsubmit={(e) => { e.preventDefault(); addItem(); }} class="space-y-4">
				<div>
					<label for="modal-name" class="block text-sm font-bold text-gray-700 mb-2">Nombre *</label>
					<input
						id="modal-name"
						type="text"
						bind:value={newItem.name}
						class="w-full px-4 py-3 border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:ring-2 focus:ring-orange-200 outline-none"
						required
					/>
				</div>
				<div class="grid grid-cols-2 gap-4">
					<div>
						<label for="modal-price" class="block text-sm font-bold text-gray-700 mb-2">Precio ($) *</label>
						<input
							id="modal-price"
							type="number"
							bind:value={newItem.price}
							step="0.01"
							min="0"
							class="w-full px-4 py-3 border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:ring-2 focus:ring-orange-200 outline-none"
							required
						/>
					</div>
					<div>
						<label for="modal-stock" class="block text-sm font-bold text-gray-700 mb-2">Existencias *</label>
						<input
							id="modal-stock"
							type="number"
							bind:value={newItem.stock}
							min="0"
							class="w-full px-4 py-3 border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:ring-2 focus:ring-orange-200 outline-none"
							required
						/>
					</div>
				</div>
				<div>
					<label for="modal-description" class="block text-sm font-bold text-gray-700 mb-2">Descripción</label>
					<textarea
						id="modal-description"
						bind:value={newItem.description}
						rows="3"
						class="w-full px-4 py-3 border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:ring-2 focus:ring-orange-200 outline-none resize-none"
					></textarea>
				</div>
				<div class="flex gap-4 pt-4">
					<button 
						type="button"
						onclick={() => showModal = false}
						class="flex-1 bg-gray-200 hover:bg-gray-300 text-gray-800 py-3 rounded-lg font-bold transition-colors"
					>
						Cancelar
					</button>
					<button 
						type="submit"
						disabled={loading}
						class="flex-1 bg-gradient-to-r from-orange-500 to-red-600 hover:from-orange-600 hover:to-red-700 text-white py-3 rounded-lg font-bold transition-all disabled:opacity-50"
					>
						{loading ? 'Guardando...' : 'Guardar'}
					</button>
				</div>
			</form>
		</div>
	</div>
{/if}
