<script lang="ts">
	import type { Snippet } from 'svelte';
	import type { ClassValue } from 'svelte/elements';

	interface Props {
		class?: ClassValue;
		children?: Snippet;
		intent?: 'primary' | 'secondary';
		onclick?: () => void;
	}

	let { children, class: className, onclick, intent = 'primary' }: Props = $props();
</script>

<button
	type="button"
	{onclick}
	class={[
		'cursor-pointer rounded-xl px-3 py-2 preset-3-semibold outline-none focus-visible:shadow-[0_0_0_3px_var(--color-neutral-900),0_0_0_5px_var(--color-blue-400)]',
		intent === 'primary'
			? 'bg-blue-600 text-neutral-0 hover:bg-blue-400'
			: 'bg-neutral-0 text-neutral-900 hover:bg-neutral-0/90',
		className
	]}
>
	{#if children}
		{@render children()}
	{/if}
</button>
