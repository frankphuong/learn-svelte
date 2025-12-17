<!-- logic -->
<script lang="ts">
  let value = $state(0);
  import Todo from "./components/Todo.svelte";
</script>

<!-- marup -->
<Todo />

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
