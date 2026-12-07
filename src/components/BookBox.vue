<template>

<div class="bookbox"> 
    <div v-for="book of books" :key="book.id">
         <BookCard :book="book" /> 
    </div>
</div>

</template>

<script>
import BookCard from './BookCard.vue';
export default {
  name: 'BookBox',
  props:{
    books: Array
  },
  components:{
    BookCard
  }
};

</script>

<style scoped>
.bookbox{
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 20px;
    padding: 1em;
}
</style>