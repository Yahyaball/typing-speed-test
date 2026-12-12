<script lang="ts">
	import { tick } from 'svelte';
	import data from '../lib/data/data.json';
	import LogoSmall from '../lib/assets/images/logo-small.svg?component';
	import PersonalBest from '../lib/assets/images/icon-personal-best.svg?component';
	import DownArrow from '../lib/assets/images/icon-down-arrow.svg?component';
	import SelectButton from '#lib/components/SelectButton.svelte';
	import Button from '#lib/components/Button.svelte';

	type Results = {
		wpm: number;
		accuracy: number;
		correct: number;
		incorrect: number;
		time: number;
	};

	function pickPassage(): string {
		return data.easy.length > 0 ? data.easy[Math.floor(Math.random() * data.easy.length)].text : '';
	}
	const DURATION = 60;
	let maxTyped = $state(0);
	let mistaken = $state<boolean[]>([]);
	let passage = $state(pickPassage());
	let inputEl: HTMLTextAreaElement | undefined = $state();
	let typed = $state('');
	let startedAt = $state<number | null>(null);
	let elapsed = $state(0);
	let finished = $state(false);
	let results = $state<Results | null>(null);
	let bestScore = $state<number | null>(null);

	const targetChars = $derived(Array.from(passage));
	const typedChars = $derived(Array.from(typed));
	const displayChars = $derived(
		targetChars.map((char, i) => {
			const status =
				i >= typedChars.length ? 'pending' : typedChars[i] === char ? 'correct' : 'incorrect';
			return { char, status };
		})
	);
	const mistakeCount = $derived(mistaken.filter(Boolean).length);
	const accuracy = $derived(maxTyped === 0 ? 100 : ((maxTyped - mistakeCount) / maxTyped) * 100);
	const correctChars = $derived(displayChars.filter((c) => c.status === 'correct').length);
	const wpm = $derived(elapsed > 0 ? correctChars / 5 / (elapsed / 60) : 0);
	const timeLeft = $derived(Math.max(0, DURATION - elapsed));

	const blockedKeys = [
		'ArrowUp',
		'ArrowDown',
		'ArrowLeft',
		'ArrowRight',
		'Home',
		'End',
		'PageUp',
		'PageDown'
	];

	function pinCaretToEnd() {
		if (!inputEl) return;
		const end = inputEl.value.length;
		if (inputEl.selectionStart !== end || inputEl.selectionEnd !== end) {
			inputEl.setSelectionRange(end, end);
		}
	}

	function finishTest() {
		if (finished) return;
		elapsed = startedAt ? Math.min(DURATION, Math.floor((Date.now() - startedAt) / 1000)) : elapsed;
		const correct = displayChars.filter((c) => c.status === 'correct').length;
		const incorrect = displayChars.filter((c) => c.status === 'incorrect').length;
		results = {
			wpm: elapsed > 0 ? Math.round(correctChars / 5 / (elapsed / 60)) : 0,
			accuracy: Math.round(accuracy),
			correct,
			incorrect,
			time: elapsed
		};
		if (bestScore === null || results.wpm > bestScore) {
			bestScore = results.wpm;
		}
		finished = true;
	}

	function handleInput(e: Event & { currentTarget: HTMLTextAreaElement }) {
		if (finished) return;
		if (startedAt === null) startedAt = Date.now();
		const next = e.currentTarget.value;
		if (next.length > typed.length) {
			const nextChars = Array.from(next);
			const nextLen = nextChars.length;
			if (nextLen > typedChars.length) {
				for (let i = typedChars.length; i < nextLen; i++) {
					if (nextChars[i] !== targetChars[i]) mistaken[i] = true;
				}
				maxTyped = Math.max(maxTyped, nextLen);
			}
		}
		typed = next;
		pinCaretToEnd();
		if (Array.from(next).length >= targetChars.length) {
			finishTest();
		}
	}

	function start() {
		if (startedAt === null && !finished) startedAt = Date.now();
		inputEl?.focus();
		pinCaretToEnd();
	}

	async function restart() {
		passage = pickPassage();
		typed = '';
		maxTyped = 0;
		mistaken = [];
		startedAt = null;
		elapsed = 0;
		finished = false;
		results = null;
		await tick();
		inputEl?.focus();
		pinCaretToEnd();
	}

	function handleKeydown(e: KeyboardEvent) {
		if (blockedKeys.includes(e.key)) {
			e.preventDefault();
			return;
		}
		if (
			(e.ctrlKey || e.metaKey) &&
			!e.altKey &&
			['a', 'c', 'x', 'v', 'z', 'y'].includes(e.key.toLowerCase())
		) {
			e.preventDefault();
		}
	}

	$effect(() => {
		if (startedAt === null || finished) return;
		const start = startedAt;
		const id = setInterval(() => {
			if (finished) return;
			elapsed = Math.floor((Date.now() - start) / 1000);
			if (elapsed >= DURATION) finishTest();
		}, 250);
		return () => clearInterval(id);
	});
</script>

<header class="flex items-center justify-between">
	<h1 class="sr-only">Typing Speed Test, Type as fast as you can in 60 seconds</h1>
	<LogoSmall aria-hidden="true" />
	{#if bestScore}
		<div class="flex items-center gap-1.25">
			<PersonalBest aria-hidden="true" />
			<p class="preset-3-mobile text-neutral-400">
				Best: <em class="text-neutral-0 not-italic">{bestScore} WPM</em>
			</p>
		</div>
	{/if}
</header>
<main>
	{#if finished && results}
		<div>
			<span>{results.wpm} WPM</span>
			<span>{results.accuracy}% accuracy</span>
			<span>{results.correct} correct</span>
			<span>{results.incorrect} incorrect</span>
			<span>{results.time}s</span>
		</div>
		<button type="button" onclick={restart}>Restart</button>
	{:else}
		<div class="flex flex-col gap-4">
			<div class="flex flex-col gap-2.5 pb-2 shadow-[inset_0_-1px_0_0_var(--color-neutral-700)]">
				<div class="flex gap-2.5">
					<span class="flex flex-1 flex-col items-center gap-1 preset-3-mobile text-neutral-400">
						WPM: <span class="preset-2 text-neutral-0">{Math.round(wpm)}</span>
					</span>
					<div class="w-px bg-neutral-700"></div>
					<span class="flex flex-1 flex-col items-center gap-1 preset-3-mobile text-neutral-400">
						Accuracy: <span
							class={['preset-2', accuracy < 100 ? 'text-red-500' : 'text-neutral-0']}
						>
							{Math.round(accuracy)}%
						</span>
					</span>
					<div class="w-px bg-neutral-700"></div>
					<span class="flex flex-1 flex-col items-center gap-1 preset-3-mobile text-neutral-400">
						Time: <span class={['preset-2', startedAt ? 'text-yellow-400' : 'text-neutral-0']}>
							0:{timeLeft}
						</span>
					</span>
				</div>
				<div class="flex justify-between gap-1.25">
					<SelectButton
						dropdown
						expanded={false}
						class="flex w-full items-center justify-center gap-1.25"
					>
						Easy <DownArrow aria-hidden="true" />
					</SelectButton>
					<SelectButton
						dropdown
						expanded={false}
						class="flex w-full items-center justify-center gap-1.25"
					>
						Timed (60s)<DownArrow aria-hidden="true" />
					</SelectButton>
				</div>
			</div>
			<p class="sr-only">{passage}</p>
			<label onfocus={pinCaretToEnd} class="relative">
				{#if startedAt === null && !finished}
					<div class="absolute z-10 h-full w-full">
						<Button onclick={start} intent="primary">Primary Button</Button>
					</div>
				{/if}
				<div
					class={[
						'preset-1-regular-mobile whitespace-pre-wrap text-neutral-400',
						startedAt ? '' : 'blur-md'
					]}
				>
					{#each displayChars as item, i (i)}
						<span
							aria-hidden="true"
							class:correct={item.status === 'correct'}
							class:incorrect={item.status === 'incorrect'}
							class:cursor={i === typedChars.length}
						>
							{item.char}
						</span>
					{/each}
					<textarea
						class="sr-only"
						bind:this={inputEl}
						rows="2"
						autocomplete="off"
						autocapitalize="off"
						autocorrect="off"
						spellcheck="false"
						value={typed}
						oninput={handleInput}
						maxlength={targetChars.length}
						onkeydown={handleKeydown}
						onclick={pinCaretToEnd}
						onselect={pinCaretToEnd}
						onkeyup={pinCaretToEnd}
						onpaste={(e) => e.preventDefault()}
						oncopy={(e) => e.preventDefault()}
						oncut={(e) => e.preventDefault()}
						oncontextmenu={(e) => e.preventDefault()}
						ondrop={(e) => e.preventDefault()}
						ondragover={(e) => e.preventDefault()}
						ondragstart={(e) => e.preventDefault()}
						readonly={finished}></textarea>
				</div>
			</label>
		</div>
	{/if}
</main>

<style>
	@reference "./layout.css";
	:global(body) {
		@apply flex flex-col gap-4 bg-neutral-900 px-2 pt-2 pb-4 text-neutral-0;
	}

	.correct {
		@apply text-green-500;
	}

	.incorrect {
		@apply text-red-500 underline;
	}

	.cursor {
		@apply rounded-sm bg-neutral-0/20;
	}
</style>
