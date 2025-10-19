<script setup>
import { computed } from 'vue'

const props = defineProps(['books']);

const allBooksRead = computed(() => {
    //return props.books.isRead > 0 ? 'Yes' : 'No'

    return props.books.filter( book => book.isRead).length

});

const booksReadMessage = computed(() => {

    return allBooksRead.value >= props.books.length ? 
    "Parabens voce leu todos os livros" :
    `${ allBooksRead.value } de ${ props.books.length } livros lidos`

});

const booksReadGreen = computed(() => {

return allBooksRead.value >= props.books.length ? true : false

});


</script>

<template>

    <div class="books-read">
        <label for="progress">Seu progresso</label><br>

        <progress :value="allBooksRead" :max="books.length"></progress>

        <p :class="{booksIsReadMessage : booksReadGreen}" >{{ booksReadMessage }}</p>

    </div>


</template>

<style scoped>

.booksIsReadMessage {
  color: green;

}


</style>