<script lang="ts">
  let temperature = $state(0);
  let fahrenheit = $derived(temperature * 1.8 + 32);
</script>

<div>
  <input type="number" bind:value={temperature}> Temperature = 
  <input type="number" bind:value={fahrenheit} disabled> Fahreheit
</div>

<style>
</style>
