<script lang="ts">
    import { AlertDialog as AlertDialogPrimitive } from 'bits-ui';
    import { buttonVariants } from '#lib/shadcn/components/ui/button/index.js';
    import { cn } from '#lib/shadcn/utils.js';

    type $$Props = AlertDialogPrimitive.ActionProps;

    let className: $$Props['class'] = undefined;
    export { className as class };
</script>

<AlertDialogPrimitive.Action class={cn(buttonVariants(), className)} {...$$restProps}>
    <slot />
</AlertDialogPrimitive.Action>
