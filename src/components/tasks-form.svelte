<script lang="ts">
    let newTask = $state("");

    let {
        addTask,
        importTasks
    }: {
        addTask: (newTask: string) => void;
        importTasks : () => void;
    } = $props()

    function formSubmitted(e: SubmitEvent){
        e.preventDefault();
        addTask(newTask);
        newTask = "";
    }
</script>

<form onsubmit={formSubmitted}>
    <label>
        Task
        <input name="newTask" bind:value={newTask}/>
    </label>
    <div class="button-container">
        <button name="importTasks" type="button" onclick={() => importTasks()}>
            Import tasks
        </button>
        <button name="addTask">
            Add task
        </button>
    </div>
    
</form>

<style>
    .button-container{
        display: flex;
        justify-content: end;
    }

    form{
        margin-bottom: 2rem;
    }
</style>