<template>
    <div class="summary">
        <h3>Book Summary</h3>
        <p>Total Books: {{ books.length }}</p>
        <p>Published Books: {{ publishedCount }}</p>
        <p>Unpublished Books: {{ unpublishedCount }}</p>
    </div>
</template>

<script>
export default {
    name: 'BooksSummary',
    props: {
        books: Array
    },
    computed: {
        publishedCount() {
            return this.books.filter(book => book.published).length;
        },
        unpublishedCount() {
            return this.books.filter(book => !book.published).length;
        }
    }
}
</script>

<style scoped>
.summary{
    background-color: lightgray;
    border: 2px solid black;
    border-radius: 10px;
    padding: 1rem;
    margin-top: 1rem;
    margin-bottom: 1rem;
    text-align: center;
}

</style>