<script lang="ts">
  import { onMount } from "svelte";
  import TasksForm from "./components/tasks-form.svelte";
  import TasksList from "./components/tasks-list.svelte";
  import type { Filter, Task } from "./types";

  let message = "Tasks";

  let fileInput: HTMLInputElement | null = null;

  let tasks = $state<Task[]>([]);
  let currentFilter = $state<Filter>("all");

  const STORAGE_KEY = "myapp.tasks";

  onMount(() => {
    try {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (raw) {
        const parsed: Task[] = JSON.parse(raw);
        tasks.splice(0, tasks.length, ...parsed);
      }
    } catch (err) {
      console.error("Couldn't load tasks:", err);
    }
  });

  $effect(() => {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(tasks));
    } catch (err) {
      console.error("Couldn't safe tasks:", err);
    }
  });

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

  function exportTasks(){
    let tasksJson = JSON.stringify(tasks);
    const blob = new Blob([tasksJson], { type: "application/json" });
    const url = URL.createObjectURL(blob);

    const a = document.createElement("a");
    a.href = url;
    a.download = "myTasks.json";
    a.click();

    URL.revokeObjectURL(url);
  }

  function importTasks() {
    fileInput?.click();
  }

  async function onFileSelected(e: Event) {
    const input = e.currentTarget as HTMLInputElement;
    const file = input.files?.[0];
    if (!file) return;

    const isJSON = file.type === "application/json" || file.name.endsWith(".json");
    if (!isJSON) {
      input.value = ""; // reset
      return;
    }

    try {
      const text = await file.text();
      const parsed = JSON.parse(text);

      if (!Array.isArray(parsed)) throw new Error("Ungültiges Format (kein Array).");
      for (const t of parsed) {
        if (
          typeof t?.id !== "string" ||
          typeof t?.title !== "string" ||
          typeof t?.done !== "boolean"
        ) {
          throw new Error("Ungültige Task-Struktur.");
        }
      }

      tasks.splice(0, tasks.length, ...parsed as Task[]);
    } catch (err) {
      console.error(err);
    } finally {
      input.value = "";
    }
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
  <TasksForm {addTask} {importTasks}/>
  {#if countTasksTotal > 0}
    <div class="button-container">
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
  <TasksList tasks={filteredTasks} {toggleDone} {removeTask} {exportTasks}/>
  <!-- Verstecktes File-Input -->
  <input
    type="file"
    accept="application/json,.json"
    bind:this={fileInput}
    onchange={onFileSelected}
    style="position:absolute; width:1px; height:1px; opacity:0; pointer-events:none;"
  />
</main>

<style>
  
</style>
