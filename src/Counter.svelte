<script lang="ts">
  let counter = $state(0);
</script>


<form class="flex-gap">
  <input type="number" bind:value={counter} disabled>

  <button type="button" on:click={() =>counter++}>Count {counter}</button>
</form>



<style></style>
