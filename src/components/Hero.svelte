<script lang="ts">
  import type { ComponentType } from "svelte";

  // Fixed banner across the top of the window, under the window buttons,
  // matching Soplos ISO Builder 3.0 and Soplos Kernel Installer 3.0. Dragging it
  // moves the window. The controls of the program go in its slot, at the right.
  export let title: string;
  export let description: string = "";
  export let icon: ComponentType;
</script>

<div
  class="shrink-0 px-7 pt-12 pb-5 min-h-[176px] flex items-end gap-4 border-b border-border"
  style="background-color: #141416;
    background-image:
      linear-gradient(to right, #141416 0%, transparent 18%, transparent 82%, #141416 100%),
      linear-gradient(rgba(20, 20, 22, 0.5), rgba(20, 20, 22, 0.92)),
      url('/assets/hero/sys-cleaner-background.jpg');
    background-size: 100% 100%, 100% 100%, clamp(780px, 72%, 980px) auto;
    background-position: center, center, center 58%;
    background-repeat: no-repeat;"
  data-tauri-drag-region
>
  <div class="flex items-center gap-4 flex-1 min-w-0" data-tauri-drag-region>
    <div class="w-[46px] h-[46px] rounded-lg grid place-items-center bg-white/15 text-white shrink-0">
      <svelte:component this={icon} size={23} />
    </div>
    <div class="min-w-0" data-tauri-drag-region>
      <!-- One line each: a text too long for the window is cut, and shown whole on hover. -->
      <h2 class="text-[1.4rem] font-bold text-white drop-shadow-sm truncate" title={title} data-tauri-drag-region>{title}</h2>
      {#if description}
        <p class="text-[0.84rem] text-white/85 drop-shadow-sm mt-1 truncate" title={description} data-tauri-drag-region>{description}</p>
      {/if}
    </div>
  </div>
  <div class="shrink-0 flex items-center gap-1.5">
    <slot />
  </div>
</div>
