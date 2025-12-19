<!-- logic -->
<script lang="ts">
  let value = $state(0);
  // import Todo from "./components/Todo.svelte";
  import Counter from "./Counter.svelte";
  import TemperatureConverter from "./TemperatureConverter.svelte";
  import Flight from "./Flight.svelte";
</script>

<!-- markup -->
<Counter />
<br><br><br>

<TemperatureConverter />
<br>

<Flight />

<!-- style -->
<style>
  :global {
    h1 {
      color: red;
    }

    p {
      color: green;
    }
  }
</style>
