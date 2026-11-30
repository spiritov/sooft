<script lang="ts">
	import type { Snippet } from 'svelte';

	type Props = {
		children: Snippet;
		selected: boolean;
		onclick: () => void;
		ondblclick?: () => void;
		oncontextmenu?: (() => void) | null;
	};

	let { children, selected, onclick, ondblclick, oncontextmenu = null }: Props = $props();
</script>

<button
	class="button {selected ? 'button-selected' : 'button-unselected'}"
	{onclick}
	oncontextmenu={(e) => {
		if (oncontextmenu !== null) {
			e.preventDefault();
			oncontextmenu();
		}
	}}
	{ondblclick}
>
	{@render children()}
</button>
