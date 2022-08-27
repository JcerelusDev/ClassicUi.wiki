### The use of form class

The form class is used to design your contact form or an other form you wish to design.

you should use the flex class first 

There are 8 form classes :

form
form-light

form-dark

form-primary

form-secondary

form-success

form-warning

form-danger


##### Example

```html
<div class=" flex form form-secondary">
<form>
<legend>Registration Form</legend>
<input type="text" placeholder="firstname">
<input type="text" placeholder="lastname">
<input type="mail" placeholder="email">
<input type="password" placeholder="password">
<br>
<button class="btn">Submit</button>
</form>
</div>
```