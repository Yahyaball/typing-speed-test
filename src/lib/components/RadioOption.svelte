<script lang="ts">
	interface Props {
		name: string;
		value: string;
		label: string;
		checked: boolean;
		onchange: (value: string) => void;
	}

	let { name, value, label, checked, onchange }: Props = $props();
</script>

<label class="flex items-center gap-1.5 px-1.25 preset-5">
	<input
		type="radio"
		{name}
		{value}
		{checked}
		onchange={() => onchange?.(value)}
		class="relative size-2 cursor-pointer appearance-none rounded-full bg-neutral-800 ring-1 ring-neutral-0 outline-none ring-inset after:absolute after:right-1/2 after:bottom-1/2 after:size-0.75 after:translate-1/2 checked:bg-blue-400 checked:ring-transparent checked:after:rounded-full checked:after:bg-neutral-900 focus-visible:shadow-[0_0_0_2px_var(--color-neutral-900),0_0_0_4px_var(--color-blue-400)]"
	/>
	{label}
</label>
