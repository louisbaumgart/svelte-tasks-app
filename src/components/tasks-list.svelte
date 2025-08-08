<script lang="ts">
    import type { Task } from "../types";

    let {
        tasks,
        toggleDone,
        removeTask,
        exportTasks
    }: {
        tasks: Task[];
        toggleDone: (task: Task) => void;
        removeTask: (task: Task) => void;
        exportTasks: () => void;
    } = $props()
</script>

<section>
    {#each tasks as task}
        <div id="div_{task.id}" class="task-card">
            <div class="task-title-chechbox">
                <input class="task-checkbox" type="checkbox" checked="{task.done}" onchange={() => toggleDone(task)}/>
                <span class:done="{task.done}">
                    {task.title}
                </span>
            </div>
            <button class="removeButton" name="removeTask" onclick={() => removeTask(task)}>
                Remove task
            </button>
        </div>
    {/each}
    {#if tasks.length > 0}
        <div class="button-container">
            <button name="exportTasks" onclick={() => exportTasks()}>
                Export tasks
            </button>
        </div>
    {/if}
</section>