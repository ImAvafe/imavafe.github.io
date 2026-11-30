<script lang="ts">
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';
	import Navbar from '$lib/components/Navbar.svelte';
	import Footer from '$lib/components/Footer.svelte';

	const navItems = [
		{
			label: '/',
			href: '/'
		},
		{
			label: '/work',
			href: '/work'
		},
		{
			label: '/blog',
			href: '/blog'
		},
		{
			label: '/links',
			href: '/links'
		}
	];
	const footerLinks = [
		{
			label: 'Source',
			href: 'https://github.com/ImAvafe/imavafe.github.io'
		}
	];

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>Ava Lynch — Avafe</title>
	<meta property="og:title" content="Ava Lynch — Avafe" />
	<meta property="og:description" content="i do the beep boop  ( • ᴗ - )&#10;&#10;HD Admin, Avalog, Loneka, etc&#10;190B+ contributed sessions" />
	<meta property="og:image" content="https://avafe.me/img/og-image.jpg" />
</svelte:head>

<div class="flex w-full flex-col items-center">
	<div class="w-full max-w-4xl outline-1 outline-border">
		<Navbar title="avafe.me" items={navItems} />
		<div class="p-4 md:p-8">
			{@render children?.()}
		</div>
		<Footer description="Copyleft 🄯 2026 Ava Lynch" links={footerLinks} />
	</div>
</div>
