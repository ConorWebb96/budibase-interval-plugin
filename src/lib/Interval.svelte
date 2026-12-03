<script>
  import { createEventDispatcher, onDestroy } from "svelte";
  import stopwatchSvg from './icons/stopwatch.svg';

  const dispatch = createEventDispatcher();
  export let interval;
  export let display = true;
  export let text = "Interval";

  let intervalID = null;

  function clearTimer() {
    if (intervalID) {
      window.clearInterval(intervalID);
      intervalID = null;
    }
  }

  function startTimer(value) {
    clearTimer();

    const seconds = Number(value);
    if (Number.isFinite(seconds) && seconds > 0) {
      intervalID = window.setInterval(() => {
        dispatch("trigger");
      }, seconds * 1000);
    }
  }

  $: startTimer(interval);

  onDestroy(() => {
    clearTimer();
  });
</script>

{#if display}
  <div class="container">
    {@html stopwatchSvg} 
    <span>{text}</span>
  </div>
{/if}

<style>
  .container {
    display: flex;
    align-items: center;
    gap: 5px;
  }
</style>
