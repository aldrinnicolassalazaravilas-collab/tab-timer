<script lang="ts">
    import { Button } from '#lib/shadcn/components/ui/button/index.ts';
    import * as Dialog from '#lib/shadcn/components/ui/dialog/index.ts';
    import { Label } from '#lib/shadcn/components/ui/label/index.ts';
    import { Slider } from '#lib/shadcn/components/ui/slider/index.ts';
    import type { Settings } from '#lib/types.ts';
    import { sounds } from '#lib/types.ts';
    import { PauseIcon, PlayIcon } from 'lucide-svelte';
    import { onDestroy } from 'svelte';

    let {
        settings,
        open = $bindable(),
        onSettingsChange,
    }: {
        settings: Settings;
        open: boolean;
        onSettingsChange: (settings: Settings) => void;
    } = $props();

    let playing = $state(false);
    let audio: HTMLAudioElement | null = null;
    let playbackRequest = 0;

    const stop_sound = () => {
        playbackRequest += 1;
        if (audio) {
            audio.pause();
            audio.currentTime = 0;
        }
        playing = false;
    };

    const play_sound = async (sound = settings.audio) => {
        if (!audio || !open) return;

        const request = ++playbackRequest;
        audio.pause();
        audio.currentTime = 0;
        audio.src = '/' + sound + '.mp3';
        audio.volume = settings.volume;

        try {
            const playback = audio.play();
            playing = true;
            await playback;
            if (request !== playbackRequest || !open) return;
        } catch {
            if (request === playbackRequest) {
                playing = false;
            }
        }
    };

    const handle_sound_change = (event: Event) => {
        const select = event.currentTarget;
        if (!(select instanceof HTMLSelectElement)) return;

        const selected_sound = sounds.find((sound) => sound === select.value);
        if (!selected_sound || selected_sound === settings.audio) return;

        onSettingsChange({ ...settings, audio: selected_sound });
        void play_sound(selected_sound);
    };

    const handle_volume_change = (volume: number) => {
        if (settings.volume !== volume) onSettingsChange({ ...settings, volume });
    };

    $effect(() => {
        const volume = settings.volume;
        if (audio) audio.volume = volume;
    });

    $effect(() => {
        if (!open) stop_sound();
    });

    const toggle_sound = () => {
        if (playing || (audio && !audio.paused)) {
            stop_sound();
            return;
        }

        void play_sound();
    };

    onDestroy(() => {
        stop_sound();
    });
</script>

<Dialog.Content>
    <Dialog.Header>
        <Dialog.Title>Settings</Dialog.Title>
    </Dialog.Header>
    <Dialog.Description>
        <div class="flex flex-col space-y-6">
            <div class="flex w-full items-center space-x-4">
                <Label for="sound" class="min-w-24 text-nowrap">Alarm Sound</Label>
                <select
                    id="sound"
                    class="flex h-10 w-full rounded-md border border-input bg-background px-3 py-2 text-sm ring-offset-background file:border-0 file:bg-transparent file:text-sm file:font-medium placeholder:text-muted-foreground focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50"
                    value={settings.audio}
                    onchange={handle_sound_change}
                >
                    {#each sounds as sound}
                        <option value={sound}>
                            {sound.charAt(0).toUpperCase() + sound.slice(1)}
                        </option>
                    {/each}
                </select>
                <Button
                    variant="ghost"
                    size="icon"
                    class="shrink-0 p-2"
                    aria-label={playing ? 'Pause alarm preview' : 'Play alarm preview'}
                    aria-pressed={playing}
                    onclick={toggle_sound}
                >
                    {#if playing}
                        <PauseIcon class="h-4 w-4" />
                    {:else}
                        <PlayIcon class="h-4 w-4" />
                    {/if}
                </Button>
            </div>
            <div class="flex w-full items-center space-x-4">
                <Label for="volume" class="min-w-24 text-nowrap">Alarm Volume</Label>
                <Slider
                    id="volume"
                    value={settings.volume}
                    onValueChange={handle_volume_change}
                    max={1}
                    min={0}
                    step={0.01}
                />
            </div>
        </div>
    </Dialog.Description>
</Dialog.Content>
<audio
    bind:this={audio}
    loop
    preload="none"
    aria-hidden="true"
    onplay={() => (playing = true)}
    onpause={() => {
        if (audio?.paused) playing = false;
    }}
></audio>
