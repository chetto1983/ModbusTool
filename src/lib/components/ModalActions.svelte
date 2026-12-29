<script lang="ts">
  import { m } from "../../paraglide/messages.js";

  // Footer of an edit modal: delete (existing item only), cancel, save. Rendered inside the
  // Modal actions snippet; save submits the modal form.
  let { isNew, onremove, oncancel }: { isNew: boolean; onremove: () => void; oncancel: () => void } = $props();
</script>

{#if !isNew}<button type="button" class="btn ghost" onclick={onremove}>{m.common_delete()}</button>{/if}
<span class="spacer"></span>
<button type="button" class="btn" onclick={oncancel}>{m.common_cancel()}</button>
<button type="submit" class="btn primary">{m.common_save()}</button>
