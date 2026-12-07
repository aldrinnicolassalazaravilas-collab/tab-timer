<script lang="ts">
    import { AlertDialog as AlertDialogPrimitive } from 'bits-ui';

    // Svelte reads this declaration when inferring the component's public props.
    // eslint-disable-next-line @typescript-eslint/no-unused-vars
    type $$Props = AlertDialogPrimitive.PortalProps;
</script>

<AlertDialogPrimitive.Portal {...$$restProps}>
    <slot />
</AlertDialogPrimitive.Portal>
