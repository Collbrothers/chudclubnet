<script lang="ts">
	import './layout.css';
	import { onMount } from 'svelte';

	let { children } = $props();

	let chud = $state(false);

	onMount(() => {
		chud = document.documentElement.dataset.theme === 'chud';
	});

	function toggleTheme() {
		chud = !chud;
		if (chud) {
			document.documentElement.dataset.theme = 'chud';
		} else {
			delete document.documentElement.dataset.theme;
		}
		try {
			localStorage.setItem('theme', chud ? 'chud' : 'normal');
		} catch {
			// storage unavailable, theme just won't persist
		}
	}
</script>

<svelte:head><link rel="icon" href="/favicon.png" /></svelte:head>
<header class="mx-auto flex w-full max-w-3xl justify-end px-4 pt-4">
	<button
		type="button"
		class="theme-toggle cursor-pointer rounded-lg px-3 py-1.5 text-sm text-neutral-300 ring ring-neutral-700 hover:text-white hover:ring-orange-500"
		aria-pressed={chud}
		onclick={toggleTheme}
	>
		{chud ? 'Normal mode' : 'Chud mode ✨'}
	</button>
</header>
<main class="mx-auto max-w-3xl flex-1 px-4 py-16 text-neutral-50">
	{@render children()}
</main>
<footer class="mx-auto max-w-3xl pb-6 text-center text-neutral-50">
	<p>Made with &#129505; from Sweden</p>
</footer>
