<script lang="ts">
	import Timer from './Timer.svelte';

	interface Task {
		id: number;
		task: string;
		current: boolean;
	}
	let tasks: Task[] = $state([]);
	let newTask: string = $state('');
	let currentTasks = $derived(
		tasks.filter((task) => {
			return task.current === true;
		})
	);

	// $inspect(tasks, currentTasks).with(console.log);
</script>

<div class="mb-12">
	<h1 class="mb-4 text-2xl font-bold">Task board</h1>
	<form
		onsubmit={(e) => {
			e.preventDefault();
			tasks.push({ id: tasks.length, task: newTask, current: false });
		}}
	>
		<label for="task">Enter new task</label>
		<input type="text" id="task" placeholder="Learn Svelte" bind:value={newTask} />
		<button type="submit">Add task</button>
	</form>
</div>

<div class="grid grid-cols-2">
	<div class="flex flex-col">
		<h2 class="mb-2 text-xl font-bold">Tasks</h2>
		<ul class="mb-4 pl-5">
			{#each tasks as task (task.id)}
				<li>
					<label>
						<input type="checkbox" bind:checked={task.current} />
						<span>{task.task}</span>
					</label>
				</li>
			{/each}
		</ul>
		<button
			onclick={() => {
				tasks = tasks.filter((task) => {
					return task.current === false;
				});
			}}>Remove task(s)</button
		>
	</div>

	<div class="flex flex-col">
		<h2 class="mb-2 text-xl font-bold">Current Tasks</h2>
		<ul class="pl-5">
			{#each currentTasks as currentTask (currentTask.id)}
				<li>
					<div class="flex gap-8">
						<span>{currentTask.task}</span>
						<Timer />
					</div>
				</li>
			{/each}
		</ul>
	</div>
</div>

<style>
	button {
		border: 1px solid black;
		border-radius: 10px;
		width: 125px;
		height: 40px;
	}
</style>
