<script lang="ts">
	import type { Snippet } from 'svelte';
	import type { ClassValue } from 'svelte/elements';

	interface Props {
		ref?: HTMLButtonElement | undefined;
		class?: ClassValue;
		children?: Snippet;
		intent?: 'primary' | 'secondary' | 'tertiary';
		onclick?: () => void;
	}

	let {
		ref = $bindable(undefined),
		children,
		class: className,
		onclick,
		intent = 'primary'
	}: Props = $props();
</script>

<button
	type="button"
	bind:this={ref}
	{onclick}
	class={[
		'cursor-pointer rounded-xl preset-3-semibold outline-none focus-visible:shadow-[0_0_0_3px_var(--color-neutral-900),0_0_0_5px_var(--color-blue-400)]',
		intent === 'primary'
			? 'bg-blue-600 px-3 py-2 text-neutral-0 hover:bg-blue-400'
			: intent === 'secondary'
				? 'bg-neutral-0 px-3 py-2 text-neutral-900 hover:bg-neutral-0/90'
				: 'min-h-7 bg-neutral-800 px-2 py-1.25 hover:bg-neutral-700',
		className
	]}
>
	{#if children}
		{@render children()}
	{/if}
</button>
