<script lang="ts">
	import {
		items,
		overlay,
		players,
		settings,
		type ControlsPlayerInfo,
		type Items,
		type Player
	} from '$lib/storage.svelte';
	import Button from './Button.svelte';

	type Props = {
		sideKey: 'leftPlayer' | 'rightPlayer';
		key: keyof Player;
		item: keyof Items;
	};

	let { item, sideKey, key }: Props = $props();
	let playerEdit = $state(false);
	let playerEditIndex = $state(0);
</script>

<div class="button-container">
	{#each items.current[item] as value, i (i)}
		{@const selected = (overlay.current[sideKey][key] ?? items.current[item].at(0)) === value}
		<Button
			{selected}
			onclick={() => {
				// @ts-expect-error can index
				overlay.current[sideKey][key] = value;
			}}
			oncontextmenu={() => {
				// reset if deleting selected
				if (overlay.current[sideKey][key] === value) {
					// @ts-expect-error can index
					overlay.current[sideKey][key] = items.current[item].at(0) ?? '';
				}
				items.current[item].splice(items.current[item].indexOf(value), 1);
				if (key === 'name') {
					// remove player too
					players.current.splice(
						players.current.findIndex((p) => value in p),
						1
					);
				}
			}}
			ondblclick={() => {
				playerEdit = !playerEdit;
				playerEditIndex = players.current.findIndex((p) => value in p);
			}}
		>
			<!-- should never be undefined -->
			{@const player = players.current.find((p) => value in p) as ControlsPlayerInfo}
			<div class="flex flex-col gap-0.5">
				<div class="flex gap-1">
					{#if settings.current.enableFlags && player.flag}
						<span class="fi fi-{player.flag}"></span>
					{/if}
					{#if settings.current.enableAvatars && player.avatarURL}
						<img
							src={player.avatarURL}
							alt=""
							class="size-6 object-cover object-center {selected ? '' : 'opacity-35'}"
							draggable="false"
						/>
					{/if}
					<span class="text-black/75">{player.tag}</span>
					{value}
				</div>

				<!-- edit player values -->
				{#if playerEdit && playerEditIndex === i}
					<div class=" bg-obs-background py-1 text-ctp-text">
						{#if settings.current.enableFlags}
							<input
								class="input"
								placeholder="edit flag (alpha-2 code)"
								onkeypress={(e) => {
									if (e.key === 'Enter') {
										const value = (e.target as HTMLInputElement).value;
										if (value.length !== 2) return;
										players.current.at(playerEditIndex)!.flag = value;
									}
								}}
							/>
							<button
								class="button-remove"
								onclick={() => {
									players.current.at(playerEditIndex)!.flag = '';
								}}>remove</button
							>
						{/if}

						{#if settings.current.enableAvatars}
							<input
								class="input"
								placeholder="edit avatar URL"
								onkeypress={(e) => {
									if (e.key === 'Enter') {
										const value = (e.target as HTMLInputElement).value;
										players.current.at(playerEditIndex)!.avatarURL = value;
									}
								}}
							/>
							<button
								class="button-remove"
								onclick={() => {
									players.current.at(playerEditIndex)!.avatarURL = '';
								}}>remove</button
							>
						{/if}

						{#if settings.current.enableTags}
							<input
								class="input"
								placeholder="edit tag"
								onkeypress={(e) => {
									if (e.key === 'Enter') {
										const value = (e.target as HTMLInputElement).value;
										players.current.at(playerEditIndex)!.tag = value;
									}
								}}
							/>
							<button
								class="button-remove"
								onclick={() => {
									players.current.at(playerEditIndex)!.tag = '';
								}}>remove</button
							>
						{/if}
					</div>
				{/if}
			</div>
		</Button>
	{/each}
</div>
