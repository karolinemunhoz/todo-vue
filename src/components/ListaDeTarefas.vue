<script setup>
const props = defineProps(['tarefas', 'mensagemVazia']);
</script>

<template>
    <div class="mt-4">
        <p v-if="props.tarefas.length === 0" class="text-center text-muted">
            {{ props.mensagemVazia }}
        </p>

        <ul v-else class="list-group">
            <li class="list-group-item" v-for="tarefa in props.tarefas" :key="tarefa.titulo">
                <input type="checkbox" :id="tarefa.titulo" :checked="tarefa.finalizada"
                    @change="evento => tarefa.finalizada = evento.target.checked" />

                <label class="ms-3" :class="{ done: tarefa.finalizada }" :for="tarefa.titulo">
                    {{ tarefa.titulo }}
                </label>
            </li>
        </ul>
    </div>
</template>

<style scoped>

    .done {
        text-decoration: line-through;
    }
</style>
