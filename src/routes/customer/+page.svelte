<script>
	import { onMount } from 'svelte';

	const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:3000';

	let items = $state([]);
	let selectedItem = $state(null);
	let quantity = $state(1);
	let customerData = $state({
		name: '',
		address: '',
		phone: ''
	});
	let loading = $state(false);
	let error = $state('');
	let success = $state('');
	let showCart = $state(false);

	onMount(() => {
		loadItems();
	});

	async function loadItems() {
		try {
			const response = await fetch(`${API_URL}/items`);
			items = await response.json();
		} catch (err) {
			error = 'Error al cargar productos: ' + err.message;
		}
	}

	async function placeOrder() {
		if (!selectedItem) {
			error = 'Selecciona un producto primero';
			return;
		}

		if (!customerData.name || !customerData.address || !customerData.phone) {
			error = 'Completa todos tus datos';
			return;
		}

		if (quantity < 1 || quantity > selectedItem.stock) {
			error = `Cantidad inválida. Existencias: ${selectedItem.stock}`;
			return;
		}

		loading = true;
		error = '';
		success = '';

		try {
			const response = await fetch(`${API_URL}/orders`, {
				method: 'POST',
				headers: { 'Content-Type': 'application/json' },
				body: JSON.stringify({
					itemId: selectedItem.id,
					quantity: quantity,
					customerName: customerData.name,
					customerAddress: customerData.address,
					customerPhone: customerData.phone
				})
			});

			if (!response.ok) {
				const data = await response.json();
				throw new Error(data.message || 'Error al crear pedido');
			}

			success = '🎉 ¡Pedido realizado con éxito!';
			selectedItem = null;
			quantity = 1;
			customerData = { name: '', address: '', phone: '' };
			showCart = false;
			await loadItems();
		} catch (err) {
			error = 'Error al realizar pedido: ' + err.message;
		} finally {
			loading = false;
		}
	}

	function selectItem(item) {
		if (item.stock === 0) return;
		selectedItem = item;
		quantity = 1;
		error = '';
		success = '';
		showCart = true;
	}
	
	let totalPrice = $derived(selectedItem ? (selectedItem.price * quantity).toFixed(2) : '0.00');
</script>

<div class="p-8">
	<!-- Header -->
	<div class="mb-6">
		<h1 class="text-3xl font-black text-gray-900 mb-1">Catálogo de Productos</h1>
		<p class="text-gray-600">Selecciona los productos que deseas comprar</p>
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

	<!-- Products List -->
	<div class="space-y-4 mb-8">
		{#each items as item (item.id)}
			<div class="bg-white rounded-lg shadow-md p-6 hover:shadow-lg transition-shadow {selectedItem?.id === item.id ? 'ring-4 ring-orange-500' : ''}">
				<div class="flex justify-between items-start">
					<div class="flex-1">
						<div class="flex items-center gap-4 mb-2">
							<h3 class="text-xl font-black text-gray-900">{item.name}</h3>
							{#if selectedItem?.id === item.id}
								<span class="bg-orange-500 text-white text-xs px-3 py-1 rounded-full font-bold">Seleccionado</span>
							{/if}
						</div>
						<p class="text-gray-600 mb-4">{item.description || 'Sin descripción'}</p>
						<div class="flex items-center gap-6">
							<span class="text-2xl font-black text-orange-600">${item.price}</span>
							<span class="px-3 py-1 rounded-full text-sm font-bold {item.stock > 10 ? 'bg-green-100 text-green-800' : item.stock > 0 ? 'bg-yellow-100 text-yellow-800' : 'bg-red-100 text-red-800'}">
								{item.stock === 0 ? 'Sin stock' : `${item.stock} disponibles`}
							</span>
						</div>
					</div>
					<button
						onclick={() => selectItem(item)}
						disabled={item.stock === 0}
						class="ml-6 bg-gradient-to-r from-orange-500 to-red-600 hover:from-orange-600 hover:to-red-700 disabled:from-gray-400 disabled:to-gray-500 text-white px-6 py-3 rounded-lg font-bold transition-all disabled:cursor-not-allowed"
					>
						{item.stock === 0 ? 'Agotado' : 'Seleccionar'}
					</button>
				</div>
			</div>
		{:else}
			<div class="bg-white rounded-lg shadow-md p-12 text-center">
				<div class="text-5xl mb-4">🏪</div>
				<p class="text-gray-600 font-semibold">No hay productos disponibles</p>
			</div>
		{/each}
	</div>
</div>

<!-- Floating Cart -->
{#if showCart && selectedItem}
	<div class="fixed bottom-0 right-0 left-0 md:left-auto md:w-96 bg-white shadow-2xl border-t-4 border-orange-500 z-40">
		<div class="p-6 max-h-[80vh] overflow-y-auto">
			<div class="flex justify-between items-center mb-4">
				<h2 class="text-xl font-black text-gray-900">Realizar Pedido</h2>
				<button onclick={() => { showCart = false; selectedItem = null; }} class="text-gray-500 hover:text-gray-700 text-2xl">×</button>
			</div>

			<div class="mb-6 p-4 bg-orange-50 rounded-lg border-2 border-orange-200">
				<h3 class="font-bold text-gray-900 mb-2">{selectedItem.name}</h3>
				<p class="text-sm text-gray-600 mb-2">Precio unitario: <span class="font-bold text-orange-600">${selectedItem.price}</span></p>
			</div>

			<form onsubmit={(e) => { e.preventDefault(); placeOrder(); }} class="space-y-4">
				<div>
					<label for="cart-quantity" class="block text-sm font-bold text-gray-700 mb-2">Cantidad</label>
					<input
						id="cart-quantity"
						type="number"
						bind:value={quantity}
						min="1"
						max={selectedItem.stock}
						class="w-full px-4 py-3 border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:ring-2 focus:ring-orange-200 outline-none text-center text-xl font-bold"
						required
					/>
				</div>

				<div class="bg-green-50 border-2 border-green-300 rounded-lg p-4 text-center">
					<p class="text-sm text-gray-600 mb-1">Total</p>
					<p class="text-3xl font-black text-green-700">${totalPrice}</p>
				</div>

				<div class="space-y-3">
					<div>
						<label for="cart-name" class="block text-sm font-bold text-gray-700 mb-2">Nombre Completo *</label>
						<input
							id="cart-name"
							type="text"
							bind:value={customerData.name}
							placeholder="Juan Pérez"
							class="w-full px-4 py-3 border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:ring-2 focus:ring-orange-200 outline-none"
							required
						/>
					</div>
					<div>
						<label for="cart-address" class="block text-sm font-bold text-gray-700 mb-2">Dirección *</label>
						<input
							id="cart-address"
							type="text"
							bind:value={customerData.address}
							placeholder="Calle 123, Ciudad"
							class="w-full px-4 py-3 border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:ring-2 focus:ring-orange-200 outline-none"
							required
						/>
					</div>
					<div>
						<label for="cart-phone" class="block text-sm font-bold text-gray-700 mb-2">Teléfono *</label>
						<input
							id="cart-phone"
							type="tel"
							bind:value={customerData.phone}
							placeholder="1234567890"
							class="w-full px-4 py-3 border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:ring-2 focus:ring-orange-200 outline-none"
							required
						/>
					</div>
				</div>

				<button 
					type="submit"
					disabled={loading || selectedItem.stock === 0}
					class="w-full bg-gradient-to-r from-orange-500 to-red-600 hover:from-orange-600 hover:to-red-700 disabled:from-gray-400 disabled:to-gray-500 text-white py-4 rounded-lg font-bold text-lg transition-all disabled:cursor-not-allowed"
				>
					{loading ? '⏳ Procesando...' : '🚀 Confirmar Pedido'}
				</button>
			</form>
		</div>
	</div>
{/if}
