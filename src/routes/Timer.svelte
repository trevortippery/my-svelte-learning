<script lang="ts">
	let seconds = $state(0);
	let interval: ReturnType<typeof setInterval> | null = $state(null);

	function formatTime(totalSeconds: number) {
		const hrs = Math.floor(totalSeconds / 3600);
		const mins = Math.floor((totalSeconds % 3600) / 60);
		const secs = totalSeconds % 60;

		return `${hrs.toString().padStart(2, '0')}:${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`;
	}

	function startTimer() {
		if (interval) return;

		interval = setInterval(() => {
			seconds++;
		}, 1000);
	}

	function stopTimer() {
		if (interval) {
			clearInterval(interval);
			interval = null;
		}
	}

	function resetTimer() {
		stopTimer();
		seconds = 0;
	}
</script>

<div>
	<div>
		{formatTime(seconds)}
	</div>
	<button onclick={startTimer}>Start</button>
	<button onclick={stopTimer}>Stop</button>
	<button onclick={resetTimer}>Reset</button>
</div>
