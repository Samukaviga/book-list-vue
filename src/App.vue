<script setup>
import { ref, reactive } from 'vue';
import Books from './components/Books.vue';
import BookProgress from './components/BookProgress.vue';
import AddBook from './components/AddBook.vue';


// reactive para objetos
let books = reactive([
  {
    id: 1,
    title: "History of Europe",
    cover:
      "../src/assets/images/history-of-europe.jpg",
    isRead: true,
    isbn: "0-395-07157-8",
    author: "Daniel Trejo",
  },
  {
    id: 2,
    title: "Penguin Classics",
    cover:
      "../src/assets/images/pinguin.jpg",
    isRead: false,
    isbn: "0-395-07157-8",
    author: "Daniel Trejo, Jon Snow",
  },
  {
    id: 3,
    title: "Becoming",
    cover:
      "../src/assets/images/becoming.jpg",
    isRead: false,
    isbn: "0-395-07157-8",
    author: "Daniel Trejo",
  },
  {
    id: 4,
    title: "Sonnets",
    cover:
      "../src/assets/images/sonnets.jpg",
    isRead: false,
    isbn: "0-395-07157-8",
    author: "Daniel Trejo",
  },
]);


function emitAddBook(newBook) {

  //Math.max pega o valor maior do array
  newBook.id = Math.max(...books.map( element => element.id)) + 1

  books.push(newBook)

  showAddBook.value = false

}

let showAddBook = ref(false)

function toggleIsRead(id) {

  books.forEach(function (book) { if (book.id == id) book.isRead = !book.isRead });


}

function openAddBook() {

  showAddBook.value = true

}

function closeAddBook() {

  showAddBook.value = false

}




</script>

<template>

  <div v-if="!showAddBook" class="container">
    <h1>📖 Meus Livros</h1>
    <div class="header-btns">
      <button @click="openAddBook" class="btn">
        Adicionar Livro +
      </button>
    </div>

    <div class="books-container">
      <Books @toggle-is-read="toggleIsRead" :books="books" />

      <BookProgress :books="books" />

    </div>

  </div>

  <div v-else class="container">
    <AddBook @emit-add-book="emitAddBook" @close-add-book="closeAddBook" />
  </div>



</template>

<style scoped>

</style>
