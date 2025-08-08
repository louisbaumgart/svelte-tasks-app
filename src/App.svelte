<script lang="ts">
  import TasksForm from "./components/tasks-form.svelte";
  import TasksList from "./components/tasks-list.svelte";
  import type { Filter, Task } from "./types";

  let message = "Tasks";

  let tasks = $state<Task[]>([]);
  let currentFilter = $state<Filter>("all");

  let countTasksTotal = $derived(tasks.length);
  let countTasksDone = $derived(tasks.filter(task => task.done).length);
  let filteredTasks = $derived.by(() => {
    switch (currentFilter) {
      case "all":
        return tasks;
        break;
      case "done":
        return tasks.filter((t) => t.done);
        break;
      case "todo":
        return tasks.filter((t) => !t.done);
        break;
      default:
        break;
    }
    return tasks;
  });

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

  function toggleFilter(
    filter: Filter,
    btnDiv: HTMLDivElement,
    btn: HTMLButtonElement
  ) {
    currentFilter = filter;

    for (const btnEl of btnDiv.querySelectorAll("button")) {
      btnEl.classList.remove("filter-button-selected");
    }

    btn.classList.add("filter-button-selected");
  }
</script>

<main>
  <h1>{message}</h1>
  <TasksForm {addTask}/>
  {#if countTasksTotal > 0}
    <div class="task-filters">
      <button onclick={(el) => toggleFilter("all", el.currentTarget.parentElement as HTMLDivElement, el.currentTarget)}>All</button>
      <button onclick={(el) => toggleFilter("todo", el.currentTarget.parentElement as HTMLDivElement, el.currentTarget)}>Todo</button>
      <button onclick={(el) => toggleFilter("done", el.currentTarget.parentElement as HTMLDivElement, el.currentTarget)}>Done</button>
    </div>
  {/if}
  
  {#if countTasksTotal > 0}
    <p>
      {countTasksDone} / {countTasksTotal} tasks are done.
    </p>
  {:else}
    <p>
      Add a task to get started.
    </p>
  {/if}
  <TasksList tasks={filteredTasks} {toggleDone} {removeTask}/>
</main>

<style>
  
</style>
