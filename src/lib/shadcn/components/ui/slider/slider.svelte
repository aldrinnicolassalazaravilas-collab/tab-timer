<script lang="ts">
    import { Slider as SliderPrimitive } from 'bits-ui';
    import { cn } from '#lib/shadcn/utils.js';

    type $$Props = Omit<
        SliderPrimitive.RootProps,
        'type' | 'value' | 'onValueChange' | 'child' | 'children'
    > & {
        value?: number;
        onValueChange?: (value: number) => void;
    };

    let className: $$Props['class'] = undefined;
    export let value: number = 0;
    export let onValueChange: ((value: number) => void) | undefined = undefined;
    export { className as class };
</script>

<SliderPrimitive.Root
    type="single"
    {value}
    {onValueChange}
    class={cn('relative flex w-full touch-none select-none items-center', className)}
    {...$$restProps}
>
    <span class="relative h-1.5 w-full grow overflow-hidden rounded-full bg-primary/20">
        <SliderPrimitive.Range class="absolute h-full bg-primary" />
    </span>
    <SliderPrimitive.Thumb
        index={0}
        class="block h-4 w-4 rounded-full border border-primary/50 bg-background shadow transition-colors focus-visible:outline-none focus-visible:ring-1 focus-visible:ring-ring disabled:pointer-events-none disabled:opacity-50"
    />
</SliderPrimitive.Root>
