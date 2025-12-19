<script lang="ts">
  let selected: 'one-way' | 'return' = $state('one-way');
  let startDate = $state();
  let endDate = $state();

  function handleSubmit(e: Event) {
    e.preventDefault();
    alert(`You have booked a ${selected} flight on ${startDate}`)
  }
</script>


<form onsubmit={handleSubmit} >
  <select bind:value={selected}>
    <option value="one-way">one-way flight</option>
    <option value="return">return flight</option>
  </select>
</form>



<style>
</style>
