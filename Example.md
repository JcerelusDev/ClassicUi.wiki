# How to ClassicUi css ?

``` html
<!DOCTYPE html>
<html>
<head>
<title>MyCssLibrary</title>
 <meta name="viewport" content="width=device-width,user-scalable=no,initial-scale=1.1">
<link rel="styleSheet" href="cssui.css">
</head>
<body>

<!-- header has many different background (primary ,secondary,success , warning , danger) 
The same can apply to navbar, footer and button
-->

<header class="header header-secondary">JcerelusDev</header>

<nav class="navb navb-secondary">
<a class="bars" href="#" data-menu="bars">&equiv;</a>
<a href="#">Home</a>
<a href="#">Services</a>
<a href="#">Dashboard</a>
<a href="#">Preferences</a>
<a href="#">Our Team</a>
<a href="#">Projects</a>
<a href="#">Contact</a>
<a href="#">About_us</a>
</nav>

<div class="sidebar sidebar-secondary">
 <a class="cross" href="#">&times;</a>
<a href="#">Home</a>
<a href="#">Services</a>
<a href="#">Dashboard</a>
<a href="#">Preferences</a>
<a href="#">Our Team</a>
<a href="#">Projects</a>
<a href="#">Contact</a>
<a href="#">About_us</a>
</div>

<!--
Those flex class below are for layout.

flex is standard 
for larger screen = 4 columns.
for mobile screen = 1 columns.

flex-3 is  for larger screen only = 3 columns.

flex-2 is for mobile device = 2 columns

and card is to add 3d effect
-->

<div class="container">
<div class="flex page-title">
<h4 class="text">Page Big Title learn more</h4>
</div>
<div class="flex flex-2 flex-3 card">
<!--<h4 class="flex-title">CSSUI test</h4>
--><p>I am a paragraph and i think
that i am a responsive <br> system made using CSSUI,
it is an amazing system</p>
</div>

<div class="flex flex-2 flex-3 card">
<p>I am a paragraph and i think that i am a responsive 
<br> system made using CSSUI,
it is an amazing system.<br>
<!--<button class="btn btn-primary">Test</button>
--></p>
</div>

<div class="flex flex-2 flex-3 card">
<p>I am a paragraph and i think
that i am a responsive <br> system made using CSSUI,
it is an amazing system</p>
</div>

<div class="flex flex-2 flex-2 flex-3 card">
<p>I am a paragraph and i think
that i am a responsive <br> system made using CSSUI,
it is an amazing system</p>
</div>

<div class="flex flex-2 flex-3 card">
<p>I am a paragraph and i think
that i am a responsive <br> system made using CSSUI,
it is an amazing system</p>
</div>

<div class="flex flex-2  flex-3 card">
<p>I am a paragraph and i think
that i am a responsive <br> system made using CSSUI,
it is an amazing system</p>
</div>

<div class="flex flex-2 flex-3 card">
<p>I am a paragraph and i think
that i am a responsive <br> system made using CSSUI,
it is an amazing system</p>
</div>

<div class="flex flex-2 flex-3 card">
<p>I am a paragraph and i think
that i am a responsive <br> system made using CSSUI,
it is an amazing system</p>
</div>

<!-- the system slideshow can handle 3 differents slider 

( slider3 for 3 images)
( slider5 for 5 images)
( slider6 for 6 images)
-->

<div class="flex flex-2 ">
<div class="carousel">
<p class="carousel-items slider6 ">I am  carousel 1</p>
<p class="carousel-items slider6 ">I am  carousel 2</p>
<p class="carousel-items slider6 ">I am  carousel 3</p>
<p class="carousel-items slider6 ">I am  carousel 4</p>
<p class="carousel-items slider6 ">I am  carousel 5</p>
<p class="carousel-items slider6 ">I am  carousel 6</p>
</div>



</div>



<div class="flex">
<button class="btn btn-success">Sucess</button>
</div>
<div class="flex">
<button class="btn btn-warning">Test2</button>
</div>
<div class="flex">
<button class="btn btn-danger">Test3</button>
</div>

<!--
footer , footer-text , privacy , faq and copywrite are the system class meaning they must be used.
-->

<footer class="footer footer-secondary">
<p class="privacy"><a class="privacy" href="#">Our privacy Policy.</a></p>
<p class="faq"><a class="faq" href="#">FAQ.</a></p>
<p class="copywrite">&copy;Jcerelusdev 2022 .</p>
<p class="footer-text">We offering the best services.  </p>
<p class="footer-text">Our website using cookies. </p>
<p class="footer-text">Together we can change the world. </p>
</footer>


</div>


<script type="text/javascript">

var openSlide = document.querySelector(".sidebar")
var cross = document.querySelector(".cross")
var bars = document.querySelector(".bars")

bars.onclick = OpenSlide
cross.onclick = CloseSlide

function OpenSlide(){
openSlide.style.width="120px"
}

function CloseSlide(){
openSlide.style.width="0px"
}


</script>
</body>
</html>
```


