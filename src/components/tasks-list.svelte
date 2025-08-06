<script lang="ts">
    import type { Task } from "../types";

    let {
        tasks,
        toggleDone,
        removeTask
    }: {
        tasks: Task[];
        toggleDone: (task: Task) => void;
        removeTask: (task: Task) => void;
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
</section>