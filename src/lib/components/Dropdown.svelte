<script lang="ts">
	import type { ClassValue } from 'svelte/elements';
	import RadioOption from './RadioOption.svelte';

	interface Option {
		value: string;
		label: string;
	}

	interface Props {
		class?: ClassValue;
		options: Option[];
		value?: string;
		legend: string;
		name?: string;
		open?: boolean;
		id: string;
	}

	const fallbackName = $props.id();

	let {
		class: className,
		options,
		value = $bindable(''),
		legend,
		name = fallbackName,
		open = $bindable(false),
		id
	}: Props = $props();

	let panelEl: HTMLFieldSetElement | undefined = $state();

	$effect(() => {
		if (!open) return;

		const root = panelEl?.parentElement;
		if (!root) return;
		const handleClick = (event: MouseEvent) => {
			if (event.target instanceof Node && !root?.contains(event.target)) {
				open = false;
			}
		};
		const handleKeydown = (event: KeyboardEvent) => {
			if (event.key !== 'Escape') return;
			open = false;
			root.querySelector<HTMLButtonElement>('button')?.focus();
		};

		document.addEventListener('click', handleClick);
		window.addEventListener('keydown', handleKeydown);
		return () => {
			document.removeEventListener('click', handleClick);
			window.removeEventListener('keydown', handleKeydown);
		};
	});
</script>

<fieldset
	{id}
	hidden={!open}
	bind:this={panelEl}
	class={['rounded-lg bg-neutral-800 py-1.25', className]}
>
	<legend class="sr-only">
		{legend}
	</legend>
	<ul class="flex flex-col gap-1">
		{#each options as option (option.value)}
			<li class="group flex flex-col gap-1">
				<RadioOption
					{name}
					value={option.value}
					label={option.label}
					checked={value === option.value}
					onchange={() => (value = option.value)}
				/>
				<div class="h-px w-full bg-neutral-700 group-last:hidden"></div>
			</li>
		{/each}
	</ul>
</fieldset>
