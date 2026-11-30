<script lang="ts">
	export let title: string;
	export let description: string;
	export let icon: string;
	export let href: string;
	export let markers: string[];
	export let newTab = false;
</script>

<a
	{href}
	target={newTab ? '_blank' : undefined}
	rel={newTab ? 'noopener noreferrer' : undefined}
	class="not-prose no-underline"
>
	<div
		class="card flex flex-row gap-4 outline-1 outline-border transition-all hover:outline-2 hover:outline-primary sm:gap-6 sm:p-4"
	>
		<img
			src={icon}
			alt="Article icon."
			class="icon w-24 shrink-0 self-stretch object-cover sm:aspect-square sm:max-h-32 sm:w-32 sm:self-start"
		/>
		<div class="flex min-w-0 flex-col gap-1 py-4 pr-3 sm:p-0">
			<span class="text-[22px] leading-7 font-bold">{title}</span>
			<p class="leading-6 sm:flex-1">{description}</p>
			<p class="leading-5 font-medium">{markers.filter(Boolean).join(' • ')}</p>
		</div>
	</div>
</a>

<style>
	@media (min-width: 640px) {
		.icon {
			--s: 25px; /* the size on the corner */
			--t: 1px; /* the thickness of the border */
			--g: 6px; /* the gap between the border and image */

			padding: calc(var(--g) + var(--t));
			outline: var(--t) solid var(--color-border); /* the color here */
			outline-offset: calc(-1 * var(--t));
			mask:
				conic-gradient(at var(--s) var(--s), #0000 75%, #000 0) 0 0 / calc(100% - var(--s))
					calc(100% - var(--s)),
				conic-gradient(#000 0 0) content-box;
			transition: 0.4s;
		}
	}
</style>
