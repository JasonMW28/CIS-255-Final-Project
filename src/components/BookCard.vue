<template>
   <div :class="book.published ? 'green' : 'red'">
    <h3>{{ book.title }}</h3>

    <p>Year: {{ book.year }}</p>

    <p>
      {{ book.published ? 'Published' : 'Not Published' }}
    </p>
</div>
</template>
<script>

export default{
    name: 'BookCard',
    props:{
        book: Object
    }
}

</script>

<style scoped>
.green{
    background: green;
}
.red{
    background: red;
}
div{
    border: 2px solid black;
    margin: 1em;
    padding: 1em;
    text-align: center;
     color: black;
}
</style>
