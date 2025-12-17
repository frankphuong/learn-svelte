<script lang="ts">
  let card = $state({
    checked: false,
    description: "learn svelte",
  });
</script>

<form>
  <input id="card-id" type="checkbox" value="{card.checked}" />
  <label for="card-id">{card.description}</label>
</form>

<style>
  h3 {
    color: red;
  }
</style>
