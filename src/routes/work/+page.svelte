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

	<Metrics />

	<br />

	<h1>Portfolio</h1>

	<p>Ranked by favoritism.</p>

	<section>
		<ul class="flex list-none flex-col gap-2 p-0">
			{#each sortedProjects as project (project)}
				<li class="">
					<Article
						title={`${project.title}`}
						description={project.description}
						date={project.date}
						icon={project.icon}
						href={`/work/${project.slug}`}
						markers={[
							project.role,
							new Date(project.date).toLocaleDateString('en-US', {
								year: 'numeric',
								month: 'short'
							}),
							project.keyMetric
						]}
					/>
				</li>
			{/each}
		</ul>
	</section>
</div>
