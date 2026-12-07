<script lang="ts">
    import { Dialog as DialogPrimitive } from 'bits-ui';
    import { fade } from 'svelte/transition';
    import { cn } from '#lib/shadcn/utils.js';

    type $$Props = DialogPrimitive.OverlayProps;

    let className: $$Props['class'] = undefined;
    export { className as class };
</script>

<DialogPrimitive.Overlay
    forceMount
    class={cn('fixed inset-0 z-50 bg-background/80 backdrop-blur-sm ', className)}
    {...$$restProps}
>
    {#snippet child({ props, open })}
        {#if open}
            <div {...props} transition:fade={{ duration: 150 }}></div>
        {/if}
    {/snippet}
</DialogPrimitive.Overlay>
