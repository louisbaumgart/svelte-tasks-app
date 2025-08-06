<script lang="ts">
  import TasksForm from "./components/tasks-form.svelte";
  import TasksList from "./components/tasks-list.svelte";
  import type { Task } from "./types";

  let message = "Tasks";

  let tasks = $state<Task[]>([]);
  let countTasksTotal = $derived(tasks.length);
  let countTasksDone = $derived(tasks.filter(task => task.done).length);

  function addTask(newTask: string){
    tasks.push({
      id: crypto.randomUUID(),
      title: newTask,
      done: false
    })
  }

  function removeTask(task: Task){
    tasks = tasks.filter(t => t.id !== task.id);
  }

  function toggleDone(task: Task){
    task.done = !task.done;
  }
</script>

<main>
  <h1>{message}</h1>
  <TasksForm {addTask}/>
  {#if countTasksTotal > 0}
    <p>
      {countTasksDone} / {countTasksTotal} tasks are done.
    </p>
  {:else}
    <p>
      Add a task to get started.
    </p>
  {/if}
  <TasksList {tasks} {toggleDone} {removeTask}/>
</main>

<style>
  
</style>
