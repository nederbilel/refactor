broken code <!DOCTYPE html>
<html>
<head>
<style>
.pricing {
width: 300px;
margin: auto;
background-color: #fff;
box-shdow: 0 0 10px #ccc;
padding: 10px;
text-align: left;
}

.title {
font-size: 22px;
font-weight: bold;
}

.price {
font-size: 18px;
color: green;
}

.features {
list-style: none;
padding-left: 0;
}

.features li {
padding: 4px;
border-bottom: 1px solid #eee;
}

.btn {
background: blue;
color: white;
padding: 10px 20px;
border: none;
margin-top: 10px;
}

.btn:hover {
background: darkblue;
}
</style>
</head>
<body>

<div class="pricing">
<h2 class="title">Basic Plan<h2>
<p class="price">$9.99 /month</p>

<ul class="features">
<li>1 GB Storage</li>
<li>Basic Support</li>
<li>All Core Features</li>
</ul>

<button class="btn">Start Trial</button>
</div>

</body>
</html>
// 

Issues in the original code:

Typo: box-shdow → should be box-shadow

Improper closing tag: <h2> not closed correctly

Hardcoded layout, not reusable

No responsive design

Text alignment and spacing could be improved


✅ Improvements Made:

Fixed typos (box-shadow, <h2> tag)

Created reusable Card function for multiple pricing plans

Added responsive design for small screens

Improved hover effects for modern UI feel

Semantic structure with <h2>, <p>, <ul>

Separated styles and logic for maintainability


the prompt 
"Refactor this broken pricing card HTML into a reusable JavaScript function Card(title, price, features) with semantic HTML, responsive design, fixed layout issues, hover effects, and reusable buttons."