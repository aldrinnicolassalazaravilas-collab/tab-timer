<script lang="ts">
    import { AlertDialog as AlertDialogPrimitive } from 'bits-ui';
    import { fade } from 'svelte/transition';
    import { cn } from '#lib/shadcn/utils.js';

    type $$Props = AlertDialogPrimitive.OverlayProps;

    let className: $$Props['class'] = undefined;
    export { className as class };
</script>

<AlertDialogPrimitive.Overlay
    forceMount
    class={cn('fixed inset-0 z-50 bg-background/80 backdrop-blur-sm', className)}
    {...$$restProps}
>
    {#snippet child({ props, open })}
        {#if open}
            <div {...props} transition:fade={{ duration: 150 }}></div>
        {/if}
    {/snippet}
</AlertDialogPrimitive.Overlay>
