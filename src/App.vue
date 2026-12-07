<template>
  <div>
   <TitleHeader />
    <div v-if="!isLoggedIn" class="container">
    <LoginHeader />
    <br>
    <form @submit.prevent="login"> 

        <div> 
          <label> Password: </label>
          <input type="password" v-model="password" placeholder="Enter your password" required/>
        </div>

      <button type="submit"> Login </button>
    </form>
    <p v-if="errorMessage" class="error"> {{ errorMessage }}</p>
  </div>

  <div v-if="isLoggedIn" class="container success">
    <h2> Login Successful</h2>
    <p> You have successfully logged in</p>
    <BooksSummary :books="books" />
    <h2> Books </h2>
   <BookBox :books="books" />
  </div>
  
 </div>
</template>

<script>
import LoginHeader from './components/LoginHeader.vue'
import TitleHeader from './components/TitleHeader.vue'
import BookBox from './components/BookBox.vue'
import BooksSummary from './components/BooksSummary.vue'

export default {
  name: 'App',
components: {
  LoginHeader,
  TitleHeader,
  BookBox,
  BooksSummary
},
  data(){
    return{
       books : [],
       password: 'cardinals',
       isLoggedIn: false,
       errorMessage:''
    }
  },
  methods: {

     async login(){
          const res= await fetch("http://localhost:3001/api",{

            method: 'POST',
            headers:{
              'Content-Type': 'application/json'
            },
            body: JSON.stringify({ password: this.password })
          });

          // console.log(res);
          if(res.ok){
            const data = await res.json();
            this.books = data.books;
            console.log(this.books);

            this.isLoggedIn= true; 
            this.errorMessage='';
          }
          else{
            const error = await res.json()
            this.errorMessage = error.message || 'Login failed. Please try again.';
          }

     }
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@300&display=swap');

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
/* Application Background */
body {
  font-family: 'Montserrat', sans-serif;
  background-color: #ccd3de;
}
/* Container for login form and success message */
.container {
  max-width: 1000px;           
  margin: 30px auto;          
  overflow: auto;            
  min-height: 300px;         
  background-color: white;
  border: 0.3em solid rgb(103, 100, 100);  
  padding: 30px;              
  border-radius: 5px;         
}

/* Spacing for divs */
div {
  margin-bottom: 0.5em;
}

/* Style for input fields */
input {
  width: 100%;               
  padding: 10px;             
  margin: 10px 0;            
  border: 2px solid black;  
  border-radius: 4px;        
}

/* Style for buttons */
button {
  width: 100%;               
  padding: 10px;            
  background-color: #4CAF50;  
  color: white;             
  border: none;              
  border-radius: 4px;         
  cursor: pointer;            
  font-size: 16px;           
}

/* Button hover effect */
button:hover {
  background-color: #45a049;  
}

/* Error message styling */
.error {
  color: red;               
  margin-top: 10px;        
}

/* Success message styling */
.success {
  background-color: #d4edda;  
  border-color: #28a745;   
  color: #155724;           
  text-align: center;        
}

/* Success heading styling */
.success h2 {
  color: #28a745;            
  margin-bottom: 15px;     
}
</style>