<script lang="ts">
	import type { Snippet } from 'svelte';
	import type { ClassValue } from 'svelte/elements';

	interface Props {
		class?: ClassValue;
		children?: Snippet;
		dropdown?: boolean;
		expanded?: boolean;
		pressed?: boolean;
		controls?: string;
		onclick?: () => void;
	}

	let {
		children,
		dropdown,
		expanded,
		pressed,
		controls,
		onclick,
		class: className
	}: Props = $props();
</script>

<button
	class={[
		'cursor-pointer rounded-lg px-1.25 py-0.75 preset-5 text-neutral-0 ring-1 ring-neutral-500 outline-0 ring-inset hover:text-blue-400 hover:ring-blue-400 focus-visible:shadow-[0_0_0_2px_var(--color-neutral-900),0_0_0_4px_var(--color-blue-400)] focus:focus-visible:ring-neutral-0 aria-pressed:text-blue-400 aria-pressed:ring-blue-400',
		className
	]}
	type="button"
	aria-expanded={dropdown ? expanded : undefined}
	aria-controls={controls}
	aria-pressed={pressed}
	{onclick}
>
	{#if children}
		{@render children()}
	{/if}
</button>
