<script lang="ts">
	import Article from '$lib/components/Article.svelte';
	import Metrics from '$lib/components/Metrics.svelte';

	let { data } = $props();

	let sortedProjects = $derived.by(() => {
		let projects = data.projects;

		projects.sort((projectA, projectB) => {
			return (projectA?.priority || 1000) - (projectB?.priority || 1000);
		});

		return projects;
	});
</script>

<svelte:head>
	<title>Work - Avafe</title>
</svelte:head>

<div>
	<h1 class="[&]:mt-0">Work</h1>

	<p>Ranked by favoritism.</p>

	<Metrics />

	<br />

	<section>
		<ul class="flex list-none flex-col gap-2 p-0">
			{#each sortedProjects as project (project)}
				<li class="">
					<Article
						title={`${project.title}`}
						description={project.description}
						icon={project.icon}
						href={project.href ?? `/work/${project.slug}`}
						newTab={!!project.href}
						markers={[
							project.role,
							project.keyMetric
						]}
					/>
				</li>
			{/each}
		</ul>
	</section>
</div>
