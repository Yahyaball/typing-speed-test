<script lang="ts">
	import { onMount, tick, untrack } from 'svelte';
	import data from '../lib/data/data.json';
	import LogoSmall from '../lib/assets/images/logo-small.svg?component';
	import LogoLarge from '../lib/assets/images/logo-large.svg?component';
	import PersonalBest from '../lib/assets/images/icon-personal-best.svg?component';
	import Restart from '../lib/assets/images/icon-restart.svg?component';
	import Completed from '../lib/assets/images/icon-completed.svg?component';
	import NewPB from '../lib/assets/images/icon-new-pb.svg?component';
	import PatternStarOne from '../lib/assets/images/pattern-star-1.svg?component';
	import PatternStarTwo from '../lib/assets/images/pattern-star-2.svg?component';
	import DownArrow from '../lib/assets/images/icon-down-arrow.svg?component';
	import SelectButton from '#lib/components/SelectButton.svelte';
	import Button from '#lib/components/Button.svelte';
	import Dropdown from '#lib/components/Dropdown.svelte';
	import { MediaQuery } from 'svelte/reactivity';

	type Results = {
		wpm: number;
		accuracy: number;
		correct: number;
		incorrect: number;
		time: number;
	};

	type ResultKind = 'baseline' | 'smashed' | 'complete';
	type Difficulty = 'easy' | 'medium' | 'hard';
	type Mode = 'timed' | 'passage';

	interface Option<T extends string> {
		value: T;
		label: string;
	}

	const DURATION = 60;
	const BEST_SCORE_KEY = 'typing-speed-test-best-score';

	onMount(() => {
		const stored = localStorage.getItem(BEST_SCORE_KEY);
		if (stored !== null) {
			const parsed = Number(stored);
			if (Number.isFinite(parsed)) bestScore = parsed;
		}
	});

	$effect(() => {
		if (bestScore === null) return;
		localStorage.setItem(BEST_SCORE_KEY, String(bestScore));
	});

	function pickPassage(): string {
		if (difficulty === 'easy') {
			return data.easy.length > 0
				? data.easy[Math.floor(Math.random() * data.easy.length)].text
				: '';
		} else if (difficulty === 'medium') {
			return data.medium.length > 0
				? data.medium[Math.floor(Math.random() * data.medium.length)].text
				: '';
		} else {
			return data.hard.length > 0
				? data.hard[Math.floor(Math.random() * data.hard.length)].text
				: '';
		}
	}

	let difficulty = $state<Difficulty>('easy');
	let difficultyOpen = $state(false);
	let mode = $state<Mode>('timed');
	let modeOpen = $state(false);
	let resultKind = $state<ResultKind | null>(null);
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
	let scrollEl: HTMLElement | undefined = $state();
	let startEl: HTMLButtonElement | undefined = $state();
	let announcement = $state<string>('');
	let isFocused = $state(false);

	const difficultyOptions: Option<Difficulty>[] = [
		{ value: 'easy', label: 'Easy' },
		{ value: 'medium', label: 'Medium' },
		{ value: 'hard', label: 'Hard' }
	];

	const modeOptions: Option<Mode>[] = [
		{ value: 'timed', label: 'Timed (60s)' },
		{ value: 'passage', label: 'Passage' }
	];

	const difficultyLabel = $derived(
		difficultyOptions.find((option) => option.value === difficulty)?.label ??
			difficultyOptions[0].label
	);

	const modeLabel = $derived(
		modeOptions.find((option) => option.value === mode)?.label ?? modeOptions[0].label
	);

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
	const timeLeft = $derived(mode === 'timed' ? Math.max(0, DURATION - elapsed) : elapsed);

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
		const previousBest = bestScore;
		if (previousBest === null) {
			resultKind = 'baseline';
			bestScore = results.wpm;
		} else if (results.wpm > previousBest) {
			resultKind = 'smashed';
			bestScore = results.wpm;
		} else {
			resultKind = 'complete';
		}
		finished = true;

		if (resultKind === 'baseline') {
			announcement = `Test complete. Baseline established: ${results.wpm} words per minute, ${results.accuracy} percent accuracy.`;
		} else if (resultKind === 'smashed') {
			announcement = `High score smashed: ${results.wpm} words per minute, ${results.accuracy} percent accuracy. New personal best.`;
		} else {
			announcement = `Test complete: ${results.wpm} words per minute, ${results.accuracy} percent accuracy.`;
		}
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

	function resetTest() {
		passage = pickPassage();
		typed = '';
		maxTyped = 0;
		mistaken = [];
		startedAt = null;
		elapsed = 0;
		finished = false;
		results = null;
		resultKind = null;
	}

	async function resetAndFocusStart() {
		resetTest();
		await tick();
		startEl?.focus();
	}

	async function restart() {
		resetTest();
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
			if (mode === 'timed' && elapsed >= DURATION) finishTest();
		}, 250);
		return () => clearInterval(id);
	});

	let previousDifficulty: Difficulty = untrack(() => difficulty);
	let previousMode: Mode = untrack(() => mode);
	$effect(() => {
		if (difficulty === previousDifficulty) return;
		previousDifficulty = difficulty;
		resetTest();
	});
	$effect(() => {
		if (mode === previousMode) return;
		previousMode = mode;
		resetTest();
	});

	function formatTime(totalSeconds: number) {
		const minutes = Math.floor(totalSeconds / 60);
		const seconds = Math.floor(totalSeconds % 60);

		const paddedSeconds = String(seconds).padStart(2, '0');

		return `${minutes}:${paddedSeconds}`;
	}

	$effect(() => {
		void typed;
		if (!scrollEl || !startedAt) return;
		const cursorEl = scrollEl.querySelector('.cursor');
		if (!cursorEl) return;
		const cursorTop =
			cursorEl.getBoundingClientRect().top -
			scrollEl.getBoundingClientRect().top +
			scrollEl.scrollTop;
		scrollEl.scrollTop = Math.max(0, cursorTop - 16);
		cursorEl?.scrollIntoView({ block: 'nearest' });
	});

	const isTablet = new MediaQuery('min-width: 48rem');
</script>

<header class="flex items-center justify-between">
	<h1 class="sr-only">Typing Speed Test, Type as fast as you can in 60 seconds</h1>
	{#if isTablet.current}
		<LogoLarge aria-hidden="true" />
	{:else}
		<LogoSmall aria-hidden="true" />
	{/if}
	{#if bestScore}
		<div class="flex items-center gap-1.25">
			<PersonalBest aria-hidden="true" />
			<p class="preset-3-mobile text-neutral-400 md:preset-4">
				{isTablet.current ? 'Personal best' : 'Best'}:
				<em class="text-neutral-0 not-italic">{bestScore} WPM</em>
			</p>
		</div>
	{/if}
</header>
<p class="sr-only" aria-live="polite">{announcement}</p>
<main class="flex min-h-0 flex-1 flex-col overflow-x-auto">
	{#if finished && results}
		<div
			class={[
				'relative flex flex-1 flex-col items-center gap-[clamp(1.5rem,1.023rem+2.036vw,2rem)] bg-size-[auto_clamp(10.5rem,4rem+27.735vw,17.313rem)] bg-bottom bg-no-repeat pt-[clamp(1rem,0.523rem+2.036vw,1.5rem)] text-center md:mt-2.5',
				resultKind === 'smashed' ? 'bg-[url(../lib/assets/images/pattern-confetti.svg)]' : ''
			]}
		>
			{#if resultKind === 'smashed'}
				<NewPB aria-hidden="true" />
			{:else}
				<PatternStarOne aria-hidden="true" class="absolute right-[13px] bottom-5 -z-10" />
				<PatternStarTwo aria-hidden="true" class="absolute top-[44.5px] left-0.25 -z-10" />
				<Completed
					aria-hidden="true"
					class="rounded-full shadow-[0_0_0_7.5px_rgba(77,214,123,0.20),0_0_0_15px_rgba(77,214,123,0.10)] md:shadow-[0_0_0_1rem_rgba(77,214,123,0.20),0_0_0_2rem_rgba(77,214,123,0.10)]"
				/>
			{/if}
			<div class="flex flex-col gap-1.25 pt-[clamp(1rem,0.523rem+2.036vw,1.5rem)]">
				<h2 class="preset-1-mobile md:preset-1">
					{resultKind === 'baseline'
						? 'Baseline Established!'
						: resultKind === 'smashed'
							? 'High Score Smashed!'
							: 'Test Complete!'}
				</h2>
				<p class="preset-5 text-neutral-400 md:preset-3">
					{resultKind === 'baseline'
						? "You've set the bar. Now the real challenge begins—time to beat it."
						: resultKind === 'smashed'
							? "You're getting faster. That was incredible typing."
							: 'Solid run. Keep pushing to beat your high score.'}
				</p>
			</div>
			<div class="flex w-full flex-col gap-2 pb-2 md:flex-row md:pt-2.5 md:pb-4 lg:w-auto">
				<div
					class="flex flex-col gap-1.5 rounded-lg px-3 py-2 text-start ring-1 ring-neutral-700 ring-inset md:flex-1 lg:min-w-20 lg:flex-initial"
				>
					<span class="preset-3 text-neutral-400">WPM:</span>
					<span class="preset-2 text-neutral-0">{results.wpm}</span>
				</div>
				<div
					class="flex flex-col gap-1.5 rounded-lg px-3 py-2 text-start ring-1 ring-neutral-700 ring-inset md:flex-1 lg:min-w-20 lg:flex-initial"
				>
					<span class="preset-3 text-neutral-400">Accuracy:</span>
					<span class={['preset-2', results.accuracy < 100 ? 'text-red-500' : 'text-neutral-0']}>
						{results.accuracy}%
					</span>
				</div>
				<div
					class="flex flex-col gap-1.5 rounded-lg px-3 py-2 text-start ring-1 ring-neutral-700 ring-inset md:flex-1 lg:min-w-20 lg:flex-initial"
				>
					<span class="preset-3 text-neutral-400">Characters:</span>
					<span class="sr-only">{results.correct} correct, {results.incorrect} incorrect</span>
					<span aria-hidden="true" class="preset-2 text-neutral-500">
						<span class="text-green-500">
							{results.correct}
						</span>
						/
						<span class="text-red-500">
							{results.incorrect}
						</span>
					</span>
				</div>
			</div>
			<Button intent="secondary" class="flex items-center gap-1.25" onclick={resetAndFocusStart}>
				{resultKind === 'complete' ? 'Go Again' : 'Beat This Score'}
				<Restart aria-hidden="true" />
			</Button>
		</div>
	{:else}
		<div class="flex min-h-0 flex-1 flex-col gap-4">
			<div
				class="flex flex-col gap-[clamp(1rem,0.761rem+1.018vw,1.25rem)] pb-2 shadow-[inset_0_-1px_0_0_var(--color-neutral-700)] lg:flex-row lg:justify-between"
			>
				<div class="flex gap-2.5 md:gap-3">
					<span
						class="flex flex-1 flex-col items-center gap-1 preset-3-mobile text-neutral-400 md:flex-initial md:flex-row md:preset-3"
					>
						WPM: <span class="preset-2 text-neutral-0">{Math.round(wpm)}</span>
					</span>
					<div class="w-px bg-neutral-700"></div>
					<span
						class="flex flex-1 flex-col items-center gap-1 preset-3-mobile text-neutral-400 md:flex-initial md:flex-row md:preset-3"
					>
						Accuracy: <span
							class={['preset-2', accuracy < 100 ? 'text-red-500' : 'text-neutral-0']}
						>
							{Math.round(accuracy)}%
						</span>
					</span>
					<div class="w-px bg-neutral-700"></div>
					<span
						class="flex flex-1 flex-col items-center gap-1 preset-3-mobile text-neutral-400 md:flex-initial md:flex-row md:preset-3"
					>
						Time: <span class={['preset-2', startedAt ? 'text-yellow-400' : 'text-neutral-0']}>
							{formatTime(timeLeft)}
						</span>
					</span>
				</div>
				{#if isTablet.current}
					<div class="flex gap-2">
						<div role="radiogroup" aria-label="Difficulty" class="flex items-center gap-0.75">
							<span class="pr-1 preset-5 text-neutral-400">Difficulty:</span>
							{#each difficultyOptions as options (options.value)}
								<SelectButton
									pressed={options.value === difficulty}
									onclick={() => (difficulty = options.value)}
								>
									{options.label}
								</SelectButton>
							{/each}
						</div>
						<div class="w-px bg-neutral-700"></div>
						<div role="radiogroup" aria-label="Mode" class="flex items-center gap-0.75">
							<span class="pr-1 preset-5 text-neutral-400">Mode:</span>
							{#each modeOptions as options (options.value)}
								<SelectButton
									pressed={options.value === mode}
									onclick={() => (mode = options.value)}
								>
									{options.label}
								</SelectButton>
							{/each}
						</div>
					</div>
				{:else}
					<div class="flex justify-between gap-1.25">
						<div class="relative flex-1">
							<SelectButton
								dropdown
								expanded={difficultyOpen}
								controls="difficulty-panel"
								onclick={() => (difficultyOpen = !difficultyOpen)}
								class="flex w-full items-center justify-center gap-1.25"
							>
								{difficultyLabel}
								<DownArrow aria-hidden="true" />
							</SelectButton>
							<Dropdown
								id="difficulty-panel"
								bind:open={difficultyOpen}
								legend="Difficulty"
								options={difficultyOptions}
								bind:value={difficulty}
								class="absolute z-50 mt-1 w-full"
							/>
						</div>
						<div class="relative flex-1">
							<SelectButton
								dropdown
								expanded={modeOpen}
								controls="mode-panel"
								onclick={() => (modeOpen = !modeOpen)}
								class="flex w-full items-center justify-center gap-1.25"
							>
								{modeLabel}<DownArrow aria-hidden="true" />
							</SelectButton>
							<Dropdown
								id="mode-panel"
								bind:open={modeOpen}
								legend="Mode"
								options={modeOptions}
								bind:value={mode}
								class="absolute z-50 mt-1 w-full"
							/>
						</div>
					</div>
				{/if}
			</div>
			<p class="sr-only">{passage}</p>
			<div
				bind:this={scrollEl}
				onfocus={pinCaretToEnd}
				role="region"
				aria-label="Typing passage"
				class={[
					'grid min-h-0 flex-1 overscroll-contain',
					startedAt === null && !finished ? 'overflow-y-hidden' : 'overflow-y-auto'
				]}
			>
				{#if startedAt === null && !finished}
					<div
						class="sticky top-1/2 z-10 col-start-1 row-start-1 flex -translate-y-1/2 flex-col items-center justify-center gap-2.5 self-start text-center"
					>
						<Button bind:ref={startEl} onclick={start} intent="primary">Start Typing Test</Button>
						<span class="preset-3-semibold">Or click the text and start typing</span>
					</div>
				{/if}
				<div
					onclick={() => inputEl?.focus()}
					class={[
						'col-start-1 row-start-1 cursor-text preset-1-regular-mobile whitespace-pre-wrap text-neutral-400 md:preset-1-regular',
						startedAt ? '' : 'blur-md'
					]}
				>
					{#each displayChars as item, i (i)}
						<span
							aria-hidden="true"
							class:correct={item.status === 'correct'}
							class:incorrect={item.status === 'incorrect'}
							class:cursor={startedAt && i === typedChars.length && isFocused}
						>
							{item.char}
						</span>
					{/each}
					<textarea
						class="sr-only fixed top-0 left-0"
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
						onfocus={() => (isFocused = true)}
						onblur={() => (isFocused = false)}
						readonly={finished}></textarea>
				</div>
			</div>
		</div>
	{/if}
</main>
{#if startedAt !== null && !finished}
	<footer class="flex w-full justify-center border-t border-neutral-700 pt-3">
		<Button intent="tertiary" class="flex items-center gap-1.25" onclick={resetAndFocusStart}>
			Restart Test <Restart aria-hidden="true" />
		</Button>
	</footer>
{/if}

<style>
	@reference "./layout.css";
	:global(body) {
		@apply m-0 mx-auto flex h-dvh max-w-152 flex-col gap-[clamp(2rem,1.523rem+2.036vw,2.5rem)] overflow-hidden bg-neutral-900 px-[clamp(1rem,0.046rem+4.071vw,2rem)] pt-[clamp(1rem,0.046rem+4.071vw,2rem)] pb-[clamp(1.625rem,-0.641rem+9.669vw,4rem)] text-neutral-0 lg:w-[calc(100%-4rem)] lg:gap-8 lg:px-0;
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
