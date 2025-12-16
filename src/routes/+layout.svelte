<script>
	import '../app.css';
	import { page } from '$app/stores';
	let { children } = $props();
	
	let currentPath = $derived($page.url.pathname);
</script>

<svelte:head>
	<title>MarketHub - Tu Tienda Digital</title>
</svelte:head>

<div class="min-h-screen bg-gray-100 flex">
	<!-- Sidebar -->
	<aside class="w-64 bg-gradient-to-b from-orange-600 to-red-600 text-white shadow-2xl fixed h-full z-50">
		<div class="p-6">
			<div class="flex items-center space-x-3 mb-12">
				<div class="w-12 h-12 bg-white/20 backdrop-blur-sm rounded-lg flex items-center justify-center text-2xl">
					🏪
				</div>
				<span class="text-2xl font-black">MarketHub</span>
			</div>
			
			<nav class="space-y-2">
				<a 
					href="/" 
					class="flex items-center space-x-3 px-4 py-3 rounded-lg transition-all {currentPath === '/' ? 'bg-white/20 backdrop-blur-sm font-bold' : 'hover:bg-white/10'}"
				>
					<span class="text-xl">🏠</span>
					<span>Inicio</span>
				</a>
				<a 
					href="/seller" 
					class="flex items-center space-x-3 px-4 py-3 rounded-lg transition-all {currentPath === '/seller' ? 'bg-white/20 backdrop-blur-sm font-bold' : 'hover:bg-white/10'}"
				>
					<span class="text-xl">💼</span>
					<span>Administrador</span>
				</a>
				<a 
					href="/customer" 
					class="flex items-center space-x-3 px-4 py-3 rounded-lg transition-all {currentPath === '/customer' ? 'bg-white/20 backdrop-blur-sm font-bold' : 'hover:bg-white/10'}"
				>
					<span class="text-xl">🛍️</span>
					<span>Comprar</span>
				</a>
			</nav>
		</div>
	</aside>

	<!-- Main Content -->
	<div class="flex-1 ml-64">
		<main class="min-h-screen">
			{@render children()}
		</main>
	</div>
</div>
